# docs

[PRJ-0324] 웹훅 수신·재시도 중계 서비스

결제·주문 등에서 오는 웹훅을 안전하게 받아 실패 시 재시도하고 로그를 보여주는 중계 서비스를 소규모 개발팀에 월 구독으로 제공. 근거(추정): Hookdeck 등 전문 유료 서비스가 있어 수요는 확인되나 후발 주자의 점유 가능성은 확인 못함. 무자본 이유: Cloudflare Queues·Workers 무료 플랜 범위에서 시작(한도는 출시 전 재확인). 출처: https://hookdeck.com/webhooks/platforms/cloudflare-queues-alternatives-for-webhooks , https://webhookrelay.com/blog/hookdeck-alternative/ 설계 문서: https://docs.google.com/document/d/1COJmp_FalJkCTLu-R5o4dKvHOJijBxoNSiOdzuQ5EKo/edit

설계 문서·자료를 이 폴더에 넣습니다.
