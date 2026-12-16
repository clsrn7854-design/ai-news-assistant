# 설정 설명서

`workflow.json`을 내 n8n에서 실행하기 위한 설정 방법입니다.

## 1. 준비물

| 준비물 | 용도 |
| --- | --- |
| Docker Desktop | n8n 실행 |
| Anthropic API 키 | Claude 호출 (사용량만큼 비용 발생) |
| 네이버 메일 애플리케이션 비밀번호 | 보고서 메일 발송 (메일을 쓰지 않으면 생략 가능) |

## 2. n8n 실행

`docker-compose.yml`이 있는 폴더에서 실행합니다.

```
docker compose up -d
```

브라우저에서 `http://localhost:5678`을 열고 계정을 만듭니다. 시간대는 한국 시간(`Asia/Seoul`)으로 설정되어 있습니다.

## 3. 관심 키워드 표 만들기

1. n8n의 **Data tables**에서 **Create Data table**을 누릅니다.
2. 이름을 `keywords`로 하고 **Import CSV**로 `keywords.csv`를 가져옵니다.

| 열 | 설명 |
| --- | --- |
| `keyword` | 관심 키워드 |
| `category` | 카테고리 |
| `weight` | 가중치 (1~5, 높을수록 중요) |

## 4. 워크플로우 가져오기

새 워크플로우의 `•••` 메뉴에서 **Import JSON**을 누르고 `workflow.json`을 선택합니다.

## 5. 직접 설정해야 하는 노드

API 키, 비밀번호, 메일 주소는 보안을 위해 `workflow.json`에서 제외했습니다.

| 노드 | 설정할 것 |
| --- | --- |
| `Anthropic Chat Model` | Credential에 Anthropic API 키 등록 |
| `get_keywords` | Data table에서 `keywords` 선택 |
| `Send an Email` | SMTP Credential 등록, 보내는 주소와 받는 주소 입력 |

SMTP 설정값(네이버 메일):

| 항목 | 값 |
| --- | --- |
| User | 네이버 메일 주소 |
| Password | 애플리케이션 비밀번호 (로그인 비밀번호 아님) |
| Host | `smtp.naver.com` |
| Port | `465` |
| SSL/TLS | 켜기 |

네이버 메일의 환경설정에서 IMAP/SMTP 사용을 먼저 켜야 합니다.

## 6. 실행

- **채팅:** 채팅창에 `오늘 뉴스 정리해줘`를 입력합니다.
- **자동 실행:** **Publish**를 누르면 매일 오전 9시에 메일이 발송됩니다. 그 시간에 n8n이 실행 중이어야 합니다.

## 7. 값 바꾸기

| 바꿀 것 | 위치 |
| --- | --- |
| 관심 키워드와 가중치 | Data Table `keywords` |
| 제공처별 수집 개수, 기사 기간 | `뉴스정리` 노드의 `PER_SOURCE`, `HOURS` |
| 분류와 점수 기준 | `AI Agent` 노드의 System Message (`prompts/system_prompt.txt`와 같은 내용) |
| 실행 시각 | `매일 오전 9시` 노드 |

## 8. 문제 해결

| 증상 | 해결 방법 |
| --- | --- |
| `No model selected` | `Anthropic Chat Model`에서 모델 선택 |
| Agent 답변이 비어 있음 | `Anthropic Chat Model`의 Maximum Number of Tokens가 16000인지 확인 |
| `Invalid signature in thinking block` | Agent 프롬프트에 초 단위 시각(`{{ $now }}`)을 넣지 않고 날짜만 사용 |
| 메일 로그인 오류(535) | 애플리케이션 비밀번호와 IMAP/SMTP 사용 설정 확인 |
| 요약에 `(소개글 기준 요약)` 표시 | 기사 본문을 읽지 못한 경우로, `read_article`의 CSS Selector 확인 |
