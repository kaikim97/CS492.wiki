# Library API Document


## CustomButton.js

CustomButton component는 아래의 4가지를 props로 받습니다. 

```bash
   const { name, disabled, onClick, width } = props;
```
- name(String) : 버튼에 보여질 텍스트
- disabled(Boolean) : true이면 버튼 비활성화, false이면 버튼 활성화
- onClick(Function): 클릭 시 콜백 함수
- width(String): tailwindcss 형태로 나타낸 버튼 너비 

ex) 영화 선택 화면에서 날짜, 시간, 좌석 선택 화면으로 넘어가기 위한 버튼 
```bash
// selected : 선택된 영화의 id값을 저장하는 state
// goNext : /movieInfo 화면으로 routing 하는 함수

<CustomButton
      name="다음"
      disabled={selected == null}
      onClick={goNext}
      width="w-40 md:w-52 xl:w-2/12"
/>
```


## Ticket.js

Ticket component는 아래의 5가지를 props로 받습니다. 

```bash
   const { title, date, time, seats, price } = props;
```
- title(String) : 영화 제목
- date(String) : 길이 8의 String 으로 나타낸 날짜 정보 ex)"20211201"
- time(String) : 길이 4의 String 으로 나타낸 시간 정보 ex)"1200"
- seats(Array) : 선택된 좌석 배열 ex) ['E23']
- price(int) : 선택된 좌석 가격의 합 

ex) 예약 확인 및 개인정보 화면에서 예약 내역 보여주기
```bash
// context : state를 전역으로 관리하기 위한 API

<Ticket
      title={context.title}
      date={context.date}
      time={context.time}
      seats={context.seats}
      price={context.price}
/>
```