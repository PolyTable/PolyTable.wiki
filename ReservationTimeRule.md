### 예약시간 생성  
자신의 가게의 예약시간 생성   
URL : /api/reservationTime (POST)   
Body : `"startTime" : "12 : 30", "endTime" : "13 : 30",  "maximumHeads" : "30"`    


### 예약시간 조회   
자신의 가게의 예약시간 조회    
URL : /api/reservationTime (GET)    


### 예약시간 변경  
예약시간 변경 전 자신의 가게의 예약시간이 맞는지 검증  
URL : /api/reservationTime/{reservationTimeId} (PUT)  
Body : `"startTime" : "13 : 30", "endTime" : "15 : 30",  "maximumHeads" : "10"`     
 

### 예약시간 삭제  
예약시간 변경 전 자신의 가게의 예약시간이 맞는지 검증
URL : /api/reservationTime/{reservationTimeId} (DELETE)   

  
  


