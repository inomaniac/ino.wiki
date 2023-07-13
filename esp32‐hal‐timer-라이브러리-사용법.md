esp32-hal-timer은 ESP32 개발 보드에서 타이머 기능을 사용하기 위한 HAL(Hardware Abstraction Layer) 라이브러리입니다. 

라이브러리 포함하기
esp32-hal-timer 라이브러리를 사용하기 위해 프로젝트에 해당 라이브러리를 포함해야 합니다. Arduino IDE를 사용하는 경우, "라이브러리 관리"를 통해 라이브러리를 설치할 수 있습니다. 필요한 라이브러리를 검색하여 설치하세요.

타이머 설정하기
다음은 타이머를 설정하는 예시입니다.
=============================================================================================
#include <esp32-hal-timer.h>

hw_timer_t *timer = NULL; // 타이머 핸들러 변수

void setup() {
  // 타이머 초기화
  timer = timerBegin(0, 80, true); // 타이머 번호, 분주기 주파수 (80MHz 기준), 자동 재로딩 모드 설정
  timerAttachInterrupt(timer, &timerCallback, true); // 타이머 인터럽트 콜백 함수 연결, edge 타입 설정 (true: 하강 에지, false: 상승 에지)
  timerAlarmWrite(timer, 1000000, true); // 타이머 주기 설정 (마이크로초 단위), 자동 재로딩 모드 설정
  timerAlarmEnable(timer); // 타이머 활성화
}

void loop() {
  // 메인 루프
}

void IRAM_ATTR timerCallback() {
  // 타이머 인터럽트 콜백 함수
}

=============================================================================================




위 예시에서는 타이머를 1초마다 인터럽트를 발생시키도록 설정하였습니다. 타이머 인터럽트 콜백 함수인 timerCallback() 함수는 타이머 인터럽트가 발생할 때 호출됩니다.

타이머 제어하기
타이머를 제어하기 위해 esp32-hal-timer 라이브러리에서 제공하는 함수를 사용할 수 있습니다. 몇 가지 유용한 함수는 다음과 같습니다.

timerAttachInterrupt(hw_timer_t *timer, void (*fn)(void), bool edge): 타이머에 인터럽트 콜백 함수를 연결합니다. timer는 타이머 핸들러, fn은 인터럽트 콜백 함수, edge는 인터럽트 트리거 에지를 설정합니다.
timerDetachInterrupt(hw_timer_t *timer): 타이머의 인터럽트 콜백 함수를 연결 해제합니다.
timerAlarmWrite(hw_timer_t *timer, uint64_t alarm_value, bool autoreload): 타이머의 주기를 설정합니다. alarm_value는 주기를 나타내는 값(마이크로초 단위), autoreload는 자동 재로딩 모드를 설정합니다.
timerAlarmEnable(hw_timer_t *timer): 타이머를 활성화합니다.
timerAlarmDisable(hw_timer_t *timer): 타이머를 비활성화합니다.
위의 함수들을 사용하여 타이머를 제어하고 원하는 작업을 수행할 수 있습니다.