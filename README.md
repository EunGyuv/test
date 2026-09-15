# 아두이노 부저·LED 브릿지

`arduino_bridge.py`는 로봇에 붙은 아두이노(부저·LED)와 ROS 2 사이를 잇는 시리얼 브릿지 노드입니다. 아두이노가 USB로 라즈베리파이에만 물리적으로 연결되어 있어, 이 노드는 **라즈베리파이에서만 실행**됩니다.

켜는 신호(`/fall_confirmed`)와 끄는 신호(`/buzzer_off`)를 각각 다른 곳에서 받아, 시리얼로 문자 하나(`'1'`/`'0'`)만 전송해 아두이노를 제어합니다. 실제 LED·부저 제어 로직은 아두이노 스케치가 담당하고, 이 노드는 ROS 2 메시지를 시리얼 신호로 변환하는 역할만 합니다.

## 주요 기능

- `/fall_confirmed`가 `false → true`로 바뀌는 순간에만 부저 ON 신호 전송 (지속되는 `true` 반복 수신에 중복 반응하지 않음)
- `/buzzer_off` 수신 시 부저 OFF 신호 전송
- pyserial 미설치 또는 시리얼 포트 연결 실패 시에도 노드가 종료되지 않고 에러 로그만 남긴 채 계속 동작
- 문자 1개(`'1'`/`'0'`) 기반의 경량 시리얼 프로토콜 사용

## 파일 및 실행 경로

실행 파일:

```
src/my_patrol/my_patrol/arduino_bridge.py
```

실행:

```
ros2 run my_patrol buzzer_bridge
```

## 실행 파라미터

```
serial_port  (기본값: /dev/ttyACM1)
baud_rate    (기본값: 9600)
```

다른 포트로 실행할 경우:

```
ros2 run my_patrol buzzer_bridge --ros-args -p serial_port:=/dev/ttyACM0 -p baud_rate:=9600
```

## ROS 통신

구독 토픽:

```
/fall_confirmed   (std_msgs/Bool)
/buzzer_off       (std_msgs/String)
```

발행 토픽: 없음 — ROS 2 메시지 수신 결과를 시리얼로만 전달합니다.

수동 테스트:

```
ros2 topic pub -1 /fall_confirmed std_msgs/Bool "data: true"
ros2 topic pub -1 /buzzer_off std_msgs/String "data: 'off'"
```

## 통신 프로토콜

아두이노와는 최소한의 정보만 주고받습니다.

```
'1' → 부저 ON
'0' → 부저 OFF
```

JSON이나 구조체 없이 문자 1바이트만 쓰는 이유는, USB 시리얼의 대역폭·지연을 최소화하기 위해서입니다. 아두이노 스케치는 이 문자를 `Serial.read()`로 받아 LED·부저 상태를 전환합니다.

## 동작 로직 — 중복 트리거 방지

```
self.last_fall_state = False

def fall_confirmed_callback(self, msg):
    if msg.data and not self.last_fall_state:
        self._write(b"1")
    self.last_fall_state = msg.data
```

낙상 감지 노드는 낙상이 지속되는 동안 `/fall_confirmed`를 `true`로 반복 발행합니다. 매번 반응하면, 사람이 웹에서 부저를 꺼도(`/buzzer_off`) 다음 프레임의 `true` 수신 때 다시 켜지는 문제가 생깁니다. 그래서 `false → true`로 **새로 바뀌는 순간에만** 부저 ON 신호를 보내고, `true`가 이어지는 동안은 무시합니다.

## 결과 확인

노드 실행:

```
ros2 run my_patrol buzzer_bridge
```

시리얼 연결 실패 시 다음과 같은 에러 로그가 출력됩니다.

```
[ERROR] [buzzer_bridge]: 아두이노 시리얼 포트 연결 실패(/dev/ttyACM1): ...
```

현재 연결된 시리얼 포트 확인:

```
ls /dev/ttyACM* /dev/ttyUSB*
```

## 처리 순서

```
fall_confirmed_callback(msg)
→ msg.data가 true이고 last_fall_state가 false인지 확인
→ 조건 충족 시 _write(b"1")
→ last_fall_state 갱신

buzzer_off_callback(msg)
→ _write(b"0")

_write(cmd)
→ self.ser가 None이면 무시
→ self.ser.write(cmd) 시도
→ 실패 시 에러 로그만 남기고 계속 동작
```

## 알려진 제한 사항

- `serial_port` 기본값(`/dev/ttyACM1`)이 하드코딩되어 있어, 환경에 따라 실제 포트와 다를 수 있습니다. 실행 전 `ls /dev/ttyACM*`로 확인이 필요합니다.
- 시리얼 쓰기(write)만 있고 읽기(read)는 없어, 아두이노로부터 상태를 되돌려받지 않습니다. 아두이노가 명령을 실제로 처리했는지는 이 노드만으로는 확인할 수 없습니다.
- 시리얼 연결이 끊긴 상태에서도 노드가 계속 실행되며 에러 로그만 남기므로, 로그를 직접 확인하지 않으면 하드웨어 연결 끊김을 놓칠 수 있습니다.
- 포트를 이 노드가 단독으로 점유하므로, 같은 포트를 아두이노 IDE 시리얼 모니터 등 다른 프로그램과 동시에 열 수 없습니다.
