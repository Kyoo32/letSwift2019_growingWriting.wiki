### In-App Purchase 과정 개요 
클라이언트는 인앱구매를 위해 아래와 같은 과정이 필요합니다.
1. 등록된 product의 identity와 가격을 앱스토어로부터 얻어옵니다. 이 정보를 앱에 표시합니다.
2. (사용자의 구매 의사 표시 시) 앱스토어에 구매를 요청합니다.
3. 앱스토어가 구매를 진행하고, 구매 완료 시 앱스토어로부터 구매완료 응답을 받습니다. 이 후 콘텐츠를 표시합니다.

서비스의 서버가 있을 경우, 아래와 같은 과정이 추가될 수 있습니다.
* 1의 product identity와 가격정보를 서버에서 가져올 수 있습니다.
* 3의 완료응답을 서버에 전송하고, 서버는 앱스토어에 영수증 유효성 검사를 진행합니다. 이 후부터 콘텐츠가 표시될 수 있습니다. 

* 서비스에 클라이언트만 있는 경우 / 서비스가 클라이언트서버 구조인 경우
    * ![image](https://user-images.githubusercontent.com/7741862/68568541-3264cf00-049f-11ea-938d-c0fee9f1c399.png)/![image2](https://user-images.githubusercontent.com/7741862/68568568-43154500-049f-11ea-9f1a-e2f478ac3619.png)(사진 출처 : 참고 c)



### Store Kit 구현 개요
In-App Purchase는 Store Kit Framework를 사용하여 구현합니다. 크게 아래와 같은 두가지 동작을 구현합니다.

* product의 identity와 price정보를 얻어오기
    * SKProductsRequest가 Start를 호출할 경우, 앱 스토어 서버에 정보를 요청합니다.
    * SKProductsRequestDelegate가 받아온 정보를 처리합니다. 유효한 정보를 클라이언트 내에 셋팅할 수 있습니다.
* product을 구매하기
    * productID를 설정하여 생성된 SKPayment을 SKPaymentQueue에 추가합니다. 
    * 구매 요청이 완료되었을 경우, SKPaymentTransaction이 생성됩니다.
    * 구매를 완료했을 경우, SKPaymentTransaction를 종료합니다. 
![image3](https://user-images.githubusercontent.com/7741862/68568657-8e2f5800-049f-11ea-8285-1b7302d2b4f3.png)(사진 출처 : 참고 b)


##### 참고 링크
* a. https://developer.apple.com/library/content/documentation/NetworkingInternet/Conceptual/StoreKitGuide/Introduction.html#//apple_ref/doc/uid/TP40008267
* b. https://developer.xamarin.com/guides/ios/application_fundamentals/in-app_purchasing/part_2_-_store_kit_overview_and_retreiving_product_information/
* c. https://code.tutsplus.com/tutorials/iphone-sdk-in-app-purchases--mobile-277
* d. http://glassonion.hatenablog.com/entry/20111201/1322697417