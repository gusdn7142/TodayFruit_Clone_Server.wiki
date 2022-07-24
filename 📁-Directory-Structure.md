```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |     └── 📂 com           		
      |          └── 📂 todayfruit
      |               ├── 📂 config
      |               |    ├── 📂 secret  
      |               |    |    └── 📄 Secret.java   #jwt 키 저장으로 인해 .gitignore 처리
      |               |    ├── 📄 AwsS3Config.java
      |               |    ├── 📄 BasicException.java
      |               |    ├── 📄 BasicResponse.java
      |               |    ├── 📄 BasicResponseStatus.java
      |               |    └── 📄 SecurityConfig.java
      |               ├── 📂 src   
      |               |    ├── 📂 product                #리소스 디렉터리
      |               |    |    ├── 📂 model
      |               |    |    |    ├── 📂 domain       #도메인 디렉터리
      |               |    |    |    |    ├── 📄 Product.java
      |               |    |    |    |    └── 📄 ProductOption.java
      |               |    |    |    ├── 📂 request      #Request DTO 디렉터리
      |               |    |    |    |    ├── 📄 PatchProductReq.java
      |               |    |    |    |    └── 📄 PostProductReq.java
      |               |    |    |    ├── 📂 response     #Response DTO 디렉터리
      |               |    |    |    |    ├── 📄 GetProductAndUserRes.java
      |               |    |    |    |    ├── 📄 GetProductOptionRes.java
      |               |    |    |    |    ├── 📄 GetProductRes.java
      |               |    |    |    |    └── 📄 GetProductsRes.java
      |               |    |    |    └── 📄 ProductStatus.java
      |               |    |    ├── 📄 ProductController.java
      |               |    |    ├── 📄 ProductDao.java
      |               |    |    ├── 📄 ProductOptionDao.java
      |               |    |    └── 📄 ProductService.java
      |               |    ├── 📂 purchase               #리소스 디렉터리
      |               |    |    ├── 📂 model
      |               |    |    |    ├── 📂 domain       #도메인 디렉터리
      |               |    |    |    |    └── 📄 Purchase.java
      |               |    |    |    ├── 📂 request      #Request DTO 디렉터리
      |               |    |    |    |    └── 📄 PostPurchaseReq.java
      |               |    |    |    ├── 📂 response     #Response DTO 디렉터리
      |               |    |    |    |    └── 📄 GetPurchaseRes.java
      |               |    |    |    └── 📄 PurchaseStatus.java
      |               |    |    ├── 📄 PurchaseController.java
      |               |    |    ├── 📄 PurchaseDao.java
      |               |    |    └── 📄 PurchaseService.java
      |               |    ├── 📂 review
      |               |    |    ├── 📂 model
      |               |    |    |    ├── 📂 domain       #도메인 디렉터리
      |               |    |    |    |    ├── 📄 Review.java
      |               |    |    |    |    └── 📄 ReviewScore.java
      |               |    |    |    ├── 📂 request      #Request DTO 디렉터리
      |               |    |    |    |    ├── 📄 PatchReviewReq.java
      |               |    |    |    |    └── 📄 PostReviewReq.java
      |               |    |    |    ├── 📂 response     #Response DTO 디렉터리
      |               |    |    |    |    └── 📄 GetReviewRes.java
      |               |    |    |    └── 📄 ReviewStatus.java
      |               |    |    ├── 📄 ReviewController.java
      |               |    |    ├── 📄 ReviewDao.java
      |               |    |    ├── 📄 ReviewScoreDao.java
      |               |    |    └── 📄 ReviewService.java
      |               |    ├── 📂 user                   #리소스 디렉터리
      |               |    |    ├── 📂 model
      |               |    |    |    ├── 📂 domain       #도메인 디렉터리
      |               |    |    |    |    ├── 📄 Logout.java
      |               |    |    |    |    └── 📄 User.java
      |               |    |    |    ├── 📂 request      #Request DTO 디렉터리
      |               |    |    |    |    ├── 📄 PatchUserReq.java
      |               |    |    |    |    ├── 📄 PostLoginReq.java
      |               |    |    |    |    └── 📄 PostUserReq.java
      |               |    |    |    ├── 📂 response     #Response DTO 디렉터리
      |               |    |    |    |    ├── 📄 GetUserRes.java
      |               |    |    |    |    ├── 📄 PostAccessTokenRes.java
      |               |    |    |    |    └── 📄 PostLoginRes.java
      |               |    |    |    └── 📄 UserStatus.java
      |               |    |    ├── 📄 LogoutDao.java
      |               |    |    ├── 📄 UserController.java
      |               |    |    ├── 📄 UserDao.java
      |               |    |    └── 📄 UserService.java
      |               ├── 📂 util   
      |               |    ├── 📄 AwsS3Service.java
      |               |    ├── 📄 JwtService.java
      |               |    └── 📄 TodayFruitApplication.java
      └── 📂 resources
           ├── 📄 applicaiton.yml
           ├── 📄 application-depth.yml
           └── 📄 application-steve.yml
📄 .gitignore    
📄 build.gradle              
📄 DepthREADME.md   #뎁스의 개발일지                                                       
📄 README.md
```



