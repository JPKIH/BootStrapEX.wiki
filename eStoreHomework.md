1. Home
![home](https://user-images.githubusercontent.com/38847675/55526268-5e310280-56cf-11e9-96d4-6fabbc78d213.JPG)

접속하자마자 나오는 화면이다.                                                                                               
                                                                                                                         
 2. products
![products](https://user-images.githubusercontent.com/38847675/55526296-802a8500-56cf-11e9-921d-74fe912ac317.JPG)

/products를 받으면 ProductController에 의해 ProductService의 getProducts()를 호출하면 ProductDao에 의해 DB로부터 product테이블의 레코드를 읽어와서 model에 product라는 속성으로 붙였다. 그 후 반환된 products에 맞는 products.jsp를 tiles.def의 설정에 맞게 띄워준다.
                                                                                                                         
 3. viewProduct
![view1](https://user-images.githubusercontent.com/38847675/55526316-8fa9ce00-56cf-11e9-83b1-5515d023d856.JPG)

Products를 눌렀을 때 나타나는 page에서 각 상품 레코드의 끝의 "i"표시의 아이콘을 누르면 각 상품의 viewProduct페이지로 이동한다.
![view2](https://user-images.githubusercontent.com/38847675/55526331-a2bc9e00-56cf-11e9-9332-730f9edfbda7.JPG)
![view3](https://user-images.githubusercontent.com/38847675/55526343-b23be700-56cf-11e9-8a17-71521e5724f5.JPG)
![view4](https://user-images.githubusercontent.com/38847675/55526352-bd8f1280-56cf-11e9-93b6-89445b0abfdb.JPG)

내가 누른 상품의 productId를 productController에서 받아 최종적으로는 ProductDao를 통해 해당 product의 내용을 담아온다. 그 내용을 model을 통해 jsp파일로 넘겨 출력한다. 사진은 resources폴더의 하위에 images폴더를 만들어서 노트북.jpg, 운동화.jpg 등으로 저장해두어 
jsp파일에서는 product.name으로 접근해서 출력하게 했다.                                                                      
                                                                                                                         
 4. login
![login](https://user-images.githubusercontent.com/38847675/55526368-cd0e5b80-56cf-11e9-9664-7523aa2aee21.JPG)

/login화면이다.
login.jsp코드에서 보면 username과 pwd를 입력하게 되고 hidden으로 csrf토큰도 넘겨주어 패스워드의 암호화를 만든다. 또한 코드상단의 <c:if>를 이용하여 errorMsg나 logoutMsg가 있으면 나타나게 했다. 이는 잘못 로그인되었으면 모델을 통해 errorMsg가 넘어오기 때문이고 로그아웃이 되면 logoutMsg가 model을 통해 넘어오기 때문이다.                                                                    
                                                                                                                         5. 없는 계정으로 로그인시
![wronglogin](https://user-images.githubusercontent.com/38847675/55526382-dd263b00-56cf-11e9-8ee2-99a65afa45f9.JPG) 
 
Invalid Username and Passwrod가 빨간 색으로 나타난다. errorMsg를 출력한 것이다.       
                                                                                                                         6. admin계정 접속시
![admin](https://user-images.githubusercontent.com/38847675/55526389-eadbc080-56cf-11e9-858a-b7ac82d63a27.JPG)           

로그인에서 admin, helloadmin으로 접속하면 메뉴에 Admin Page와 logout이 나타나고, doyeon, hellodoyeon으로 접속하면 메뉴에 logout만 나타난다. 이는 menu.jsp코드에서 <c:if>를 사용하여 로그인된 계정에 따라 달리 나타나도록 작성했기 때문이다.                     
                                                                                                                         
 7. AdminPage
![adminpage](https://user-images.githubusercontent.com/38847675/55526405-f5965580-56cf-11e9-9abe-64db3bdc0134.JPG) 

ProductInventory는 하이퍼링크로 처리되어 그 글자를 누르면 ProductInventory페이지로 이동한다.       
                                                                                                                                                                                                                                                             
                                                                                                                         8. ProductInventory
![productInventory](https://user-images.githubusercontent.com/38847675/55526423-047d0800-56d0-11e9-8f21-11a9ddedecb3.JPG) 

product표에 끝에 삭제와 수정이 가능하도록 버튼이 추가되었다.                                                                 
                                                                                                                         
                                                                                                                         
 9. 삭제
![delete](https://user-images.githubusercontent.com/38847675/55526441-18286e80-56d0-11e9-8862-6e2d6d381a94.JPG)          

삭제버튼을 누르면 내부적으로 /admin/productInventory/deleteProduct로 이동하게 되어 AdminController에서는 productService의 deleteProduct함수를 호출하여 productDao에서 delete연산을 할 수 있도록 한다. 그후 redirect로 product페이지가 나타나게 한다.    
                                                                                                                        
                                                                                                                        10. 수정
![update](https://user-images.githubusercontent.com/38847675/55526459-25455d80-56d0-11e9-88f1-0089ae052c19.JPG)
![update2](https://user-images.githubusercontent.com/38847675/55526472-32fae300-56d0-11e9-8dc9-a19ed5d0f15d.JPG)         

수정할 수 있는 창이다. /admin/productInventory/updateProduct에 get방식으로 이동하여 AdminController에서는 updateProduct함수를 통해 해당 id의 product를 db로부터 받아와 model에 설정후 updateProduct로 넘긴다. updateProduct.jsp에는 기존의 입력창에 해당 상품의 정보가 담겨진 채 나타난다. 수정 후 submit버튼을 누르면 /admin/productInventory/updateProduct에 post방식으로 이동하여 AdminController의 updateProductPost함수를 통해 db의 내용까지 update시킨다.                                                 
                                                                                                                        
                                                                                                                        11. 로그아웃
![logout](https://user-images.githubusercontent.com/38847675/55526487-4148ff00-56d0-11e9-8885-1a244d610fd8.JPG)          

로그인창에 logoutMsg가 첨가되어 나타난다                                                                                   
                                                                                                                        
                                                                                                                        12. 일반계정 로그인
![doyeon](https://user-images.githubusercontent.com/38847675/55526499-4e65ee00-56d0-11e9-9d34-79cfbd4fb4b1.JPG)       
 
Admin Page가 나타나지 않는다.
