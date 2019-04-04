1. Home
![home](https://user-images.githubusercontent.com/38847675/55526268-5e310280-56cf-11e9-96d4-6fabbc78d213.JPG)

접속하자마자 나오는 화면이다. 
2. products
![products](.image/products.jpeg)
/products를 받으면 ProductController에 의해 ProductService의 getProducts()를 호출하면 ProductDao에 의해 DB로부터 product테이블의 레코드를 읽어와서 model에 product라는 속성으로 붙였다. 그 후 반환된 products에 맞는 products.jsp를 tiles.def의 설정에 맞게 띄워준다.
3. viewProduct
![view1](./image/view1.jpeg)
Products를 눌렀을 때 나타나는 page에서 각 상품 레코드의 끝의 "i"표시의 아이콘을 누르면 각 상품의 viewProduct페이지로 이동한다.
![view2](./image/view2.jpeg)
![view3](./image/view3.jpeg)
![view4](./image/view4.jpeg)
내가 누른 상품의 productId를 productController에서 받아 최종적으로는 ProductDao를 통해 해당 product의 내용을 담아온다. 그 내용을 model을 통해 jsp파일로 넘겨 출력한다. 사진은 resources폴더의 하위에 images폴더를 만들어서 노트북.jpg, 운동화.jpg 등으로 저장해두어 
jsp파일에서는 product.name으로 접근해서 출력하게 했다.
4. login
![login](./image/login.jpeg)
/login화면이다.
login.jsp코드에서 보면 username과 pwd를 입력하게 되고 hidden으로 csrf토큰도 넘겨주어 패스워드의 암호화를 만든다. 또한 코드상단의 <c:if>를 이용하여 errorMsg나 logoutMsg가 있으면 나타나게 했다. 이는 잘못 로그인되었으면 모델을 통해 errorMsg가 넘어오기 때문이고 로그아웃이 되면 logoutMsg가 model을 통해 넘어오기 때문이다.
5. 없는 계정으로 로그인시
![wronglogin](./image/wronglogin.jpeg)
6. admin계정 접속시
![admin](./image/admin.jpeg)
 로그인에서 admin, helloadmin으로 접속하면 메뉴에 Admin Page와 logout이 나타나고, doyeon, hellodoyeon으로 접속하면 메뉴에 logout만 나타난다. 이는 menu.jsp코드에서 <c:if>를 사용하여 로그인된 계정에 따라 달리 나타나도록 작성했기 때문이다.
7. AdminPage
![adminpage](./image/adminpage.jpeg)
8. ProductInventory
![productInventory](./image/productInventory.jpeg)
product표에 끝에 삭제와 수정이 가능하도록 버튼이 추가되었다.
9. 삭제
![delete](./image/delete.jpeg)
삭제버튼을 누르면 내부적으로 /admin/productInventory/deleteProduct로 이동하게 되어 AdminController에서는 productService의 deleteProduct함수를 호출하여 productDao에서 delete연산을 할 수 있도록 한다. 그후 redirect로 product페이지가 나타나게 한다. 
10. 수정
![update](./image/update.jpeg)
![update2](./image/update2.jpeg)
수정할 수 있는 창이다. /admin/productInventory/updateProduct에 get방식으로 이동하여 AdminController에서는 updateProduct함수를 통해 해당 id의 product를 db로부터 받아와 model에 설정후 updateProduct로 넘긴다. updateProduct.jsp에는 기존의 입력창에 해당 상품의 정보가 담겨진 채 나타난다. 수정 후 submit버튼을 누르면 /admin/productInventory/updateProduct에 post방식으로 이동하여 AdminController의 updateProductPost함수를 통해 db의 내용까지 update시킨다.
11. 로그아웃
![logout](./image/logout.jpeg)
로그인창에 logoutMsg가 첨가되어 나타난다
12. 일반계정 로그인
![doyeon](./image/doyeon.jpeg)
Admin Page가 나타나지 않는다.
