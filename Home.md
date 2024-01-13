# 이화여자대학교 2023학년도 학사학위 청구논문 
- 자기설계전공 트랙 : 디지털인문학
- 2023-2 학사학위 청구논문을 위키 형식에 맞추어 재편집했습니다. 출처없는 무단 복제 및 사용을 금합니다.

## I. 서론
본교에서는 2017년 입학생부터 정시 입학생을 계열별 모집으로 선발하고 있다. 이들은 1년간의 전공탐색 이후 본 전공을 결정하게 된다. 기존에 운영 중인 수강 과목 관련 시스템으로는 각각 4학기 이상 이수자와 7학기 이상 이수자를 대상으로 하는 수강 시뮬레이션 시스템과 졸업 시뮬레이션 시스템이 있다. 그러나 이는 최대 4학기 이내에서 전공결정과 복수전공 결정이 이루어지는 학생들이 대상이 아니므로 도움을 받기 어렵다. 따라서 본 연구에서는 년도별교과목기술부(2023학년도)에 기반, 4학기 미만 이수자들을 대상으로 하는 전공과목 로드맵 시스템을 설계하는 것을 목적으로 한다. 해당 시스템의 데이터와 주요 알고리즘을 오픈소스로 공개하고, 이를 통해 복수전공 결정 등을 위한 기초 교과목을 선수강하기 위한 계획 수립에 도움을 주는 시스템을 발전시킬 것을 기대한다.
## 기여
본 논문은 이화여자대학교의 수강/졸업 시뮬레이션에 기반을 두어 발전시켰다. 시스템을 구현하기 위해 만든 데이터 추출용 Python Package, 데이터 정제 및 로드맵 생성을 위한 소스 코드는 GitHub에서 이용 가능하다.
## 목차
[II. 개념 정의 및 현황 분석](https://github.com/yhjune/major_csv/wiki/II.-개념-정의-및-현황-분석)
*   A. 개념 정의
*   B. 기존 시스템 분석
*   C. 기존 시스템에서의 문제점

[III. 방법 제안](https://github.com/yhjune/major_csv/wiki/III.-방법-제안)
* A. 본 시스템의 개선 및 발전 사항
* B. 시스템 흐름도

[IV. 핵심 시스템 구현](https://github.com/yhjune/major_csv/wiki/IV.-핵심-시스템-구현)
*   A. 구현 범위
*   B. 연구 데이터 수집 및 정제
*   C. 데이터베이스 구축
*   D. 주요 알고리즘

[V. 한계 및 결론](https://github.com/yhjune/major_csv/wiki/V.-한계-및-결론)

***

## Reference
* 백진헌, 김하연, 권기원. (2021). 교과 연계 진로 탐색을 위한 인공지능 기반 고교 선택교과 및 대학 학과 추천 시스템. 정보처리학회논문지:소프트웨어 및 데이터공학, 10(1), 35-44. 
* 손지은, 김성범, 김현중, 조성준. (2015). 추천 시스템 기법 연구동향 분석. 대한산업공학회지, 41(2), 185-208. 
* 이재규, 박희성, 김우주. (2021). 네트워크 분석을 활용한 딥러닝 기반 전공과목 추천 시스템. 지능정보연구, 27(3), 95-112. 
* 이화여자대학교. (2023). 학칙시행세칙. [http://www.ewha.ac.kr/ewha/intro/rules.do?mode=view-rule&srRuleCd1=994&srRuleCd2=1010](http://www.ewha.ac.kr/ewha/intro/rules.do%5C?mode=view-rule&srRuleCd1=994&srRuleCd2=1010) 에서 2023년 12월 01일에 검색.
* 임덕선, 민연아, 임동균. (2023). 심층 강화학습 기반의 대학 전공과목 추천 시스템. 한국인터넷방송통신학회논문지, 23(4), 9-15. 
* 황용석, 김기태. (2019). 개인화 서비스 진전에 따른 자동추천 시스템 연구 동향과 방법론적 특성 연구. 사이버커뮤니케이션학보, 36(2), 221-254.
* 김용. (2012). 시멘틱 검색시스템 구축을 위한 요구사항 분석 및 설계에 관한 연구. 한국비블리아학회지, 23(1), 92-111.
* Model Tree Structures with Nested Sets. (n.d). MongoDB,Inc. https://www.mongodb.com/docs/manual/tutorial/model-tree-structures-with-nested-sets/ 에서 2023년 10월 29일에 검색
* Kerr, C., & Phaal, R. (2021). Roadmapping and roadmaps: Definition and underpinning concepts. IEEE Transactions on Engineering Management, 69(1), 6-16.
* Li, Y., & Manoharan, S. (2013, August). A performance comparison of SQL and NoSQL databases. In 2013 IEEE Pacific Rim conference on communications, computers and signal processing (PACRIM) (pp. 15-19). IEEE.