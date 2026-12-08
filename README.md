# RAG City Korean Law (MCP)

Read-only MCP server for Korean (Republic of Korea) statutes, operated by RAG City.

- Endpoint (Streamable HTTP, POST, no key): see `remotes[0].url` in [server.json](server.json)
- Tools
  - `search_korean_law` — searches laws, enforcement decrees and rules by name or keyword
  - `get_korean_law_article` — exact current article text with effective date
  - `korean_law_relations` — delegation and citation links of an article
  - `define_korean_legal_term` — where a term is defined in statute
- Data: Korea Ministry of Government Legislation open data (law.go.kr), refreshed weekly (Tue 02:00 KST) and daily (06:30 KST)
- No AI generation, no login, no personal data. Rate limit 60 requests/min per client. Not legal advice.

## 한국어 안내
대한민국 법령 조회용 읽기 전용 MCP 서버. 법령 검색, 조문 원문(시행일 포함), 위임·인용 관계, 법령 용어 정의를 돌려줌.
자료는 국가법령정보 공개 자료를 주간·일일로 갱신해 사용함. 법률 자문이 아님.

This repository holds the registry metadata (`server.json`) and the origin proof (`.well-known/agentvalcon-origin.json`).
