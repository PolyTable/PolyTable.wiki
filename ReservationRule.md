### 예약생성   
예약생성시 해당 시간에 입력한 인원을 수용할 수 있는지 유효성 검사    
고객 방문횟수 1증가
URL : /api/reservation/{reservationsTimeId} (POST)  
Body : `"phone" : "010-1234-5678", "heads" : "3"`   
 
   
### 예약변경   
예약시간에 대한 유효성검사  
예약시간 인원수에 대한 유효성 검사    
URL : /api/reservation/{reservationId} (PUT)  
Body : `"phone" : "010-1234-5678", "heads" : "3"`  


### 예약조회   
URL : /api/reservation/{reservationId} (GET)  


### 예약삭제   
고객 방문횟수 1감소  
고객 예약취소횟수 1증가    
URL : /api/reservation/{reservationId} (DELETE)   
    



