1. AI는 거래 대상의 리스트만 제공하고 최종 판단은 고정된 알고리즘이 함.
- 알고리즘은 아마 과열 여부와 제안한 개수의 조정등을 수행.
2. LLM은 네이버 MCP를 통해 뉴스정보를 얻고, 거래 현황, 고열여부는 Kurumi에게 토스 API 호출 통해 파악.
- LLM은 MCP 연결 정보와 RequestTable이라는 Kurumi API를 알고 있음. (Qwen에 고정 형식 출력 기능이 있는듯)
3. RequestSwitch는 이벤트 루프 구조로 작동? 네트워크 쓰레드를 분리하고 큐로 연결하는 방법...

<img width="1218" height="818" alt="kurumi_arch_rev2 drawio (2)" src="https://github.com/user-attachments/assets/ca5906fe-f907-4686-92f8-6a9848d779bb" />
