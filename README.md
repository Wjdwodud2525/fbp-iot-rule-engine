# FBP IoT Rule Engine

Java로 구현한 FBP(Flow-Based Programming) 기반 IoT Rule Engine입니다.

JSON으로 노드와 연결 정보를 정의하면, 엔진이 이를 실행 가능한 Flow 객체로 변환하고 노드 간 메시지를 전달합니다.
MQTT, Modbus TCP, InfluxDB 연동, HTTP API, CLI, Plugin 기반 노드 확장 구조를 포함합니다.

이 프로젝트는 IoT 데이터 처리 흐름을 코드에 고정하지 않고, Flow 정의 파일을 통해 유연하게 구성하는 구조를 학습하고 구현하는 것을 목표로 진행했습니다.

---

## 핵심 개념

### Flow

여러 Node와 Connection으로 구성된 하나의 실행 단위입니다.
JSON 설정 파일을 통해 어떤 노드를 만들고, 어떤 노드끼리 연결할지 정의합니다.

### Node

메시지를 입력받아 처리하고 다음 노드로 전달하는 처리 단위입니다.

예시 Node:

* Rule Node
* Filter Node
* Threshold Node
* Timer Node
* Delay Node
* MQTT Subscriber Node
* MQTT Publisher Node
* Modbus Reader Node
* Modbus Writer Node

### Port

Node가 메시지를 주고받는 입출력 지점입니다.

* Input Port: 메시지 수신
* Output Port: 메시지 발행

### Connection

Node와 Node 사이를 연결하여 메시지가 이동하는 경로입니다.

* Local Connection
* MQTT Bridge Connection
* Backpressure Connection

### Message

Node 간에 전달되는 데이터 단위입니다.
센서 데이터, 제어 명령, Rule 처리 결과 등을 Message로 전달합니다.

---

## 기술 스택

| 구분           | 기술                                    |
| ------------ | ------------------------------------- |
| Language     | Java 21                               |
| Build Tool   | Maven                                 |
| Test         | JUnit 5, Mockito, JaCoCo              |
| Data Format  | Jackson JSON/YAML                     |
| MQTT         | Eclipse Paho MQTT v5                  |
| HTTP API     | JDK HttpServer                        |
| HTTP Client  | JDK HttpClient                        |
| Logging      | Logback                               |
| Metrics      | InfluxDB Line Protocol                |
| Architecture | Flow Engine, Node Registry, Plugin 구조 |

---

## 주요 기능

* JSON 기반 Flow 정의 파싱
* Flow 배포, 시작, 중지, 삭제
* Node Registry 기반 노드 타입 등록 및 생성
* Node 간 Message 전달
* Rule, Filter, Threshold, Split, Merge, Delay, Counter 등 기본 처리 노드 제공
* MQTT Subscribe / Publish 노드 제공
* Modbus TCP Read / Write 노드 제공
* MQTT 기반 Bridge Connection 지원
* Node / Wire / Domain Metric 수집
* InfluxDB Exporter를 통한 메트릭 전송
* JDK HttpServer 기반 경량 HTTP API 제공
* CLI 기반 Flow 운영
* 외부 JAR Plugin 기반 노드 확장
* Backpressure Connection 전략 제공

---

## 전체 구조

```text
src/main/java/com/fbp/engine
├── core
│   └── Flow, FlowEngine, Connection, Port, Backpressure 등 핵심 엔진
├── message
│   └── 노드 간 전달되는 Message 모델
├── node
│   └── Rule, Filter, MQTT, Modbus, Timer, Delay 등 내장 노드
├── parser
│   └── JSON Flow 정의 파싱 및 Flow 생성
├── registry
│   └── Node 타입 등록 및 생성
├── plugin
│   └── NodeProvider, PluginManager, 외부 JAR Plugin 로딩
├── engine
│   └── 실행 중인 Flow 관리
├── api
│   └── JDK HttpServer 기반 REST API
├── metrics
│   └── Node, Wire, Domain Metric 수집
├── influx
│   └── InfluxDB Exporter 및 Writer
├── transport
│   └── Local Connection, MQTT Bridge Connection
├── protocol
│   └── Modbus TCP Client/Simulator, MQTT Demo
├── cli
│   └── CLI 기반 Flow 실행 및 운영
└── demo
    └── 기능별 실행 예제
```

---

## 실행 흐름

### HTTP API 기준 Flow 배포 흐름

```text
HttpApiServer
→ JsonFlowParser
→ FlowManager
→ FlowBuilder
→ NodeRegistry
→ FlowEngine
```

1. 사용자가 `POST /flows` 요청으로 Flow JSON을 전달합니다.
2. `JsonFlowParser`가 JSON을 FlowDefinition 객체로 변환합니다.
3. `FlowManager`가 Flow 배포를 담당합니다.
4. `FlowBuilder`가 정의된 노드와 연결 정보를 바탕으로 Flow 객체를 생성합니다.
5. `NodeRegistry`가 노드 타입에 맞는 Node 인스턴스를 생성합니다.
6. `FlowEngine`이 Flow를 등록하고 실행합니다.
7. Connection별 Worker Thread가 메시지를 poll하여 대상 Node의 Input Port로 전달합니다.

---

## 메시지 처리 흐름

```text
Source Node
→ Output Port
→ Connection
→ FlowEngine Worker
→ Input Port
→ Node.process()
→ 다음 Output Port
```

노드는 메시지를 직접 다음 노드에 전달하지 않고, Output Port와 Connection을 통해 메시지를 전달합니다.
이를 통해 노드 간 결합도를 낮추고, Connection 구현에 따라 로컬 전달, MQTT Bridge, Backpressure 전략 등을 다르게 적용할 수 있도록 구성했습니다.

---

## 샘플 Flow JSON

샘플 Flow 설정은 `config` 디렉터리에서 확인할 수 있습니다.

예시:

```text
config/stage3-plus-iot-sensor-flow.json
```

해당 설정 파일은 IoT 센서 데이터 흐름을 정의하고, MQTT topic 설정과 노드 연결 구성을 포함합니다.

---

## HTTP API

JDK `HttpServer`를 사용하여 경량 REST API를 구현했습니다.

예시 API:

| Method | Endpoint            | 설명         |
| ------ | ------------------- | ---------- |
| POST   | `/flows`            | Flow 배포    |
| GET    | `/flows`            | Flow 목록 조회 |
| GET    | `/flows/{id}`       | Flow 상태 조회 |
| POST   | `/flows/{id}/start` | Flow 시작    |
| POST   | `/flows/{id}/stop`  | Flow 중지    |
| DELETE | `/flows/{id}`       | Flow 삭제    |
| GET    | `/metrics`          | 메트릭 조회     |

실제 Endpoint는 코드 기준으로 확인 후 수정이 필요합니다.

---

## 외부 연동

### MQTT

MQTT Subscriber Node와 Publisher Node를 통해 MQTT Broker와 메시지를 주고받을 수 있습니다.

사용 클래스 예시:

* `MqttSubscriberNode`
* `MqttPublisherNode`
* `MqttBridgeConnection`

### Modbus TCP

Modbus Reader / Writer Node를 통해 Modbus TCP 기반 장비와 통신하는 구조를 제공합니다.

사용 클래스 예시:

* `ModbusTcpClient`
* `ModbusReaderNode`
* `ModbusWriterNode`

### InfluxDB

수집된 메트릭은 InfluxDB Line Protocol 형식으로 전송할 수 있도록 구성했습니다.

사용 클래스 예시:

* `MetricsCollector`
* `MetricsInfluxExporter`
* `InfluxDbWriter`

---

## 테스트

JUnit 5와 Mockito 기반 테스트 코드가 포함되어 있습니다.

테스트 실행:

```bash
mvn test
```

테스트 커버리지 확인이 필요한 경우 JaCoCo 설정을 통해 리포트를 확인할 수 있습니다.

---

## 구현하면서 고민한 점

### 1. Flow 정의와 실행 객체 분리

JSON 설정 파일은 단순한 정의 정보이고, 실제 실행은 Flow, Node, Connection 객체가 담당하도록 분리했습니다.
이를 통해 설정 파싱 단계와 실행 단계를 나누고, Flow 구조를 더 명확하게 관리할 수 있었습니다.

### 2. Node 확장 구조

새로운 Node 타입이 추가될 때 기존 엔진 코드를 크게 수정하지 않도록 NodeRegistry와 Provider 구조를 사용했습니다.
PluginManager를 통해 외부 JAR 기반 노드 확장도 가능하도록 구성했습니다.

### 3. Connection 추상화

Node 간 메시지 전달 방식을 Connection으로 분리했습니다.
덕분에 로컬 메시지 전달뿐만 아니라 MQTT Bridge, Backpressure 전략 등 다양한 전달 방식을 적용할 수 있도록 구성했습니다.

### 4. 메트릭 수집 위치

Node 처리량, Connection 전달량, 도메인 메트릭을 수집할 수 있도록 구성했습니다.
다만 메트릭 수집이 많아질수록 성능에 영향을 줄 수 있으므로, 실제 운영 환경에서는 수집 주기와 항목을 조정할 필요가 있습니다.

---

## 현재 한계와 개선 방향

* 현재 구조는 학습용 프로젝트이며, 상용 IoT 플랫폼 수준의 장애 복구 기능은 제한적입니다.
* Flow 상태를 영속 DB에 저장하는 구조는 포함되어 있지 않습니다.
* Kafka, RabbitMQ 같은 외부 메시지 브로커 기반 구조는 아닙니다.
* Spring Boot 기반 애플리케이션이 아니라 JDK HttpServer 기반 경량 API 구조입니다.
* 장애 발생 시 재시도, Dead Letter Queue, Flow 상태 복구 기능은 추가 개선이 필요합니다.
* 실제 운영 환경을 고려한다면 인증/인가, 설정 검증, 모니터링 대시보드, 영속 저장소 연동을 추가할 수 있습니다.

---

## 회고

이 프로젝트를 통해 단순한 CRUD 애플리케이션이 아니라, 메시지 흐름을 중심으로 동작하는 엔진 구조를 구현해볼 수 있었습니다.

특히 Flow, Node, Port, Connection 개념을 분리하면서 객체 간 책임을 나누는 방법을 학습했고, Registry와 Plugin 구조를 통해 확장 가능한 설계를 고민할 수 있었습니다.

또한 MQTT, Modbus TCP, InfluxDB 같은 IoT 관련 기술을 연동하면서 센서 데이터 처리 흐름과 메트릭 수집 구조에 대해 이해할 수 있었습니다.

