# 공통규칙
## 클래스 이름
* MainController
* BudgetAddService
* BudgetDeleteService
* BudgetEditService(추가 예정)
* BudgetInfoService
* BudgetListService
* BudgetDAO
* BudgetVO
* RequestDTO

## 데이터명

### RequestDTO


### BudgetVO
* private int contentNum
* private int balance(기록 당시 잔액)
* private String desc(수정 예정. "수입"/"지출" 두 가지의 값만 들어올 예정)
* private Date addDate(수정 예정)
* private String memo
### BudgetDAO
* private static int balance
* private Static Map<Integer, BudgetVO> budMap