# Seat Management


## Location
Implemented in [client/features/dateTimeSeatTable/components/Seat.js](https://github.com/kaikim97/CS492/blob/master/client/features/dateTimeSeatTable/components/Seat.js)
<br>
<br>

## 구성요소

### Context
```javascript
const ctx = useContext(AuthContext);   

const canvasRef = useRef(null);
const canvas = canvasRef.current;
const context = canvas.getContext("2d");
```
> ctx: Component간 데이터 공유를 위한 Context
> context: canvas Context

### State
```javascript
const [realTimeSeat, setRealSeat] = useState([]);    // Manage real-time seats
const [selectedSeat, setSeat] = useState([]);        // Manage clicked seats
const [reservedSeat, modSeat] = useState([]);        // Manage seats from DB
const [upload, setLoad] = useState(false);           // Status of Loading Data
const [totalPrice, setPrice] = useState(0);          // TP of selected seats
const [open, setOpen] = useState(false);             // Manage Modal State
const [size, setSize] = useState(                    // Manage canvas size
    [window.innerWidth, window.innerHeight]);
```
### Subscription
```javascript
const createSubscription = gql`
    subscription subscription {
      reservationUpdated {
        type
        info {
          _id
          title
          date
          time
          seats
        }
      }
    }
  `;
const { data, loading, error } = useSubscription(createSubscription);
```
> 실시간으로 다른 클라이언트에 의한 선점좌석을 좌석 배치도에 표시하기 위해 사용


<br>
<br>

## Flow
```flow
st=>start: Select Date&Time
e=>end: Enter PersonalInfo
op=>operation: Initialize seat layout
op2=>operation: Select seats
sub1=>subroutine: Get seatData from server
(preoccupied & reserved)
sub2=>subroutine: Subscription of real-time 
preoccupied seats from others



st->sub1->op->sub2->op2->e

```
<br>
<br>
<br>
<br>

### Get data from server
1. Context의 title, date, time을 이용해 해당 hall의 선점 & 예약좌석을 Request
<br>
<br>

### Initialize seat layout
1. seats-kaist.json에 담긴 좌석배치도 그리기
2. 선점이나 예약 좌석이 있을 경우 이를 그리기 
3. ```TransformWrapper```,```TransformComponent```을 이용해 Dragging & Panning 기능 구현
4. ```canvas```의 size를 ```window.innerWidth```, ```window.innerHeight```로 지정하여 브라우저 확대 축소 시 배치도가 가변적으로 움직이도록 함
<br>
<br>

### Subscription of real-time
Subscription에 의한```data```값이 바뀔 때마다 ```useEffect``` Hook을 이용하여 실시간으로 좌석배치도에 해당 좌석을 그려 줌. 이후 받은 좌석들을 state에 저장하여 해당 좌석이 클릭되지 못하게 관리함
```javascript
  useEffect(() => {
    if (!loading) {
      const realTimeData = data.reservationUpdated;
      if (
        ctx.title === realTimeData.info.title &&
        ctx.date === realTimeData.info.date &&
        ctx.time === realTimeData.info.time
      ) {
        const canvas = canvasRef.current;
        const context = canvas.getContext("2d");
        const seats = realTimeData.info.seats;
        context.lineJoin = "round";
        context.lineWidth = cornerRadius;
        seats.forEach((seat) => {
          const seatColor = codeToColor(seat[0]);
          if (realTimeData.type === "create") {
            context.fillStyle = "#808080";
            context.strokeStyle = "#808080";
            setRealSeat((realTimeSeat) => realTimeSeat.concat(seat));
          }
          if (realTimeData.type === "delete") {
            context.fillStyle = seatColor;
            context.strokeStyle = seatColor;
            setRealSeat((realTimeSeat) =>
              realTimeSeat.filter((s) => s !== seat)
            );
          }
          const [x, y] = codeToNum(seat);
          context.strokeRect(
            x + cornerRadius / 2,
            y + cornerRadius / 2,
            20 - cornerRadius,
            20 - cornerRadius
          );
          context.fillRect(
            x + cornerRadius / 2,
            y + cornerRadius / 2,
            20 - cornerRadius,
            20 - cornerRadius
          );
        });
      }
    }
  }, [data]);
```

<br>
<br>

### Selct seats
##### 클릭 이벤트 관리
```javascript
canvas.addEventListener(
"click",
function (e) {
    
    ...

    if (
      seat.lefttop.x < x &&
      seat.lefttop.x + seat.size.width > x &&
      seat.lefttop.y < y &&
      seat.lefttop.y + seat.size.height > y
    ) {
      e.preventDefault();
        
      ...

```
```addEventListener``` 함수를 사용하여 사용자가 클릭한 범위와 canvas로 그려진 좌석 범위를 비교하여 해당 범위 내에 있으면 좌석의 색깔이 변하도록 구현하였음
<br>
<br>

### Enter personalInfo
좌석 선택을 마친 이후에 '다음' 버튼을 누르면 api를 통해 DB에 해당 좌석들을 '선점' 상태로 바꿈과 동시에 개인정보입력 팝업창이 등장
```javascript
  const goNext = () => {
    ctx.setSeats(selectedSeat.sort());
    ctx.setPrice(totalPrice);

    const createReservation = apis
      .preoccupySeat({
        title: ctx.title,
        date: ctx.date,
        time: ctx.time,
        seats: selectedSeat,
      })
      .then((response) => {
        if (response.data) {
          ctx.setId(response.data._id);
          setOpen(true);
        } else {
          console.log("이미 선택된 좌석입니다");
        }
      });
  };
```


