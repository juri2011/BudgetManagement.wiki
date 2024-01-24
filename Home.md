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

* private int contentNum
* private String desc(수정 예정. "income"/"expense" 두 가지의 값만 들어올 예정)
* private int money(추가 예정)
* private Date addDate(수정 예정)
* private String memo(수정 예)

### BudgetVO
* private int contentNum
* private int balance(기록 당시 잔액)
* private int money(추가 옞ㅇ)
* private String desc(수정 예정. "수입"/"지출" 두 가지의 값만 들어올 예정)
* private Date addDate(수정 예정)
* private String memo

### BudgetDAO
* private static int balance(총 잔액 기록: 기본값 0)
* private Static Map<Integer, BudgetVO> budMap

## 메소드명
### BudgetAddService
* public void addItem(RequestDTO dto)

### BudgetDeleteService
* public void deleteItem(int contentNum)
* public boolean isItemExists()
* public int[] showAllItemsWithNum()

### BudgetEditService
* public void editItem(RequestDTO dto)
* public boolean isItemExists()

### BudgetInfoService
* public void infoIncome()
* public void infoExpense()
* public void infoMemo(String memo)

### BudgetListService
* public void list()

### BudgetDAO
* public void insert(BudgetVO vo)
* public void selectOne(BudgetVO vo)
* public void selectList(BudgetVO vo)
* public void update(BudgetVO vo)
* public int getBalance()
* public boolean isMapEmpty()
* public void remove(int contentNum)


### RequestDTO
생성자
* public RequestDTO(int contentNum, String desc, int money, memo, Date addDate);
