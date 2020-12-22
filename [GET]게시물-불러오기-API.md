|메소드|경로|설명|
|---|---|---|
|GET|/post|전체 동영상|
|GET|/post?filters=newest|최신 동영상|
|GET|/post?filters=popular|인기 동영상|


### Request Header
```
Content-Type: application/json
```

### Response

**성공**
```javascript
{
    "status": 200,
    "success": true,
    "message": "전체 게시글 조회 성공",
    "data": [
        {
            "title": "불가사리로 40억을 번 서울대생의 아이디어",
            "description": "많은 세금이 들어가고 환경 문제를 야기하는 바다의 골칫덩이 불가사리에 기술을 더해 가치를 만들고 고용도 창출하고 있는 스타트업이 있습니다.\n\n환경창업대전 환경부장관상을 수상하며 주목받은 스타트업인데요, 바로 스타스테크입니다.\n\n환경 문제를 해결하며 B2G 비즈니스로 사업을 성장시켜온 것이 스타트업으로서 독특하고 의미있는 지점이라는 생각이 드는데요, 스타스테",
            "videoURL": "https://www.youtube.com/watch?v=haPB7f7NlCY&t=14s",
            "thumbnailURL": "http://img.youtube.com/vi/haPB7f7NlCY/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "직접 만든 아이템 아마존 입점시켜 글로벌 연매출 200",
            "description": "영상 속 주인공 임이랑님은 티몬의 초창기 시절 무급 인턴으로 입사해 회사의 고속 성장을 7년 동안 함께 했던 초기 멤버인데요. \n\n임신으로 인해 직장을 퇴사하고, 출산 이후에 모유 수유에 어려움을 겪으시면서 다양한 아기띠 제품에 관심을 갖게 되었다고 합니다.  \n\n티몬 공동창업자였던 남편분의 응원과 이랑님의 용기가 더해져 직접 아기띠를 만들게 되었고, 원단",
            "videoURL": "https://www.youtube.com/watch?v=0qfqjObM50o",
            "thumbnailURL": "http://img.youtube.com/vi/0qfqjObM50o/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "지방대 개발 비전공자가 배달의민족 리드 개발자가 되기까",
            "description": "영상 속 주인공 이동욱님은 현재 배달의민족에서 정산 시스템을 담당하는 리드 개발자로 일하고 있습니다. 동욱님은 소위 말하는 무스펙, 지방대, 비전공자 출신의 개발자였는데요. \n\nSI 회사를 거쳐 포털 회사에서 개발자로 일하고 있던 당시, 배달의민족의 한 팀장님으로부터 이직 제의를 받으셨다고 해요. \n그분이 먼저 연락을 주실 수 있었던 건 동욱님이 꾸준히 글",
            "videoURL": "https://www.youtube.com/watch?v=V9AGvwPmnZU",
            "thumbnailURL": "https://img.youtube.com/vi/V9AGvwPmnZU/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "[스티브 잡스] ‘다른 것’을 생각하라(Think ‘d",
            "description": "스노우볼 채널 영상의 한글 및 영어 자막은\nhttp://www.projsnowball.com 에서 확인하실 수 있습니다!\n\n\nProject 스노우볼\n영어를 즐겁고 재미있게\n\nThis is a non-profit project not aimed at breaking copyright laws. All material remains courtesy of the",
            "videoURL": "https://www.youtube.com/watch?v=06R8FdoJAzI",
            "thumbnailURL": "http://img.youtube.com/vi/06R8FdoJAzI/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "사업 실패 후 독서실 프렌차이즈 2년 만에 연 매출 1",
            "description": "초고속 성장하고 있는 오프라인 기반의 에듀테크 스타트업 작심 독서실의 창업자 강남구 대표의 이야기입니다.\n\n고등학교 때부터 옷 장사를 하고 대학에 진학하지 않고 티켓몬스터, 그루폰 등에서 어린 나이에 영업왕, 억대 연봉을 달성하며 유명해져서 TV에도 몇 번 나왔었는데요, 베스트셀러 작가가 되며 유명해졌던 그는 군입대와 사업으로 인한 빚을 지게 되면서 대중들",
            "videoURL": "https://www.youtube.com/watch?v=k8KeSooxtzg",
            "thumbnailURL": "https://img.youtube.com/vi/k8KeSooxtzg/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "고상한 꿈보다 솔직한 욕망이 돈을 버는 이유",
            "description": "한국의 버크셔 해서웨이를 꿈꾸는 지주회사 형태의 스타트업 패스트트랙아시아의 창업자 박지웅 대표의 사업에 대한 관점을 담아봤습니다.\n\n박지웅 대표는 성인교육 1위 패스트캠퍼스와 얼마 전 위워크를 누른 공유 오피스 패스트파이브 등 다양한 회사를 창업하고 경영하고 있습니다.\n",
            "videoURL": "https://www.youtube.com/watch?v=0nX9Vc7JoT8&t=319s",
            "thumbnailURL": "https://img.youtube.com/vi/0nX9Vc7JoT8/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "인공지능 신대륙을 개척하는 한국의 탐험가들",
            "description": "이번 영상은 인공지능 스타트업 보이저엑스가 말하는 딥러닝의 현재와 미래에 관한 이야기입니다. \n\n구글 딥마인드가 개발한 인공지능 알파고가 이세돌 구단을 이긴 게 벌써 3년 전 일이 되었는데요. \n\n그때보다는 인공지능, 딥러닝에 대해 더 잘 알게 된 것 같지만, 인공지능이 얼마나 빠르게 발전하고 있는지 생각해본 적 있으신가요?\n\n프로그래밍으로 개발하기에는 너",
            "videoURL": "https://www.youtube.com/watch?v=MhyE59TVWok",
            "thumbnailURL": "https://img.youtube.com/vi/MhyE59TVWok/0.jpg",
            "likeCnt": 1
        },
        {
            "title": "[일론 머스크] 성공한 사람과 실패한 사람의 차이 (한",
            "description": "스노우볼 채널 영상의 한글 및 영어 자막은\nhttp://www.projsnowball.com 에서 확인하세요!\n\nProject 스노우볼\n영어를 즐겁고 재미있게\n\nThis is a non-profit project not aimed at breaking copyright laws. All material remains courtesy of their resp",
            "videoURL": "https://www.youtube.com/watch?v=Aq2Yov6CIOk",
            "thumbnailURL": "http://img.youtube.com/vi/Aq2Yov6CIOk/0.jpg",
            "likeCnt": 1
        }
    ]
}