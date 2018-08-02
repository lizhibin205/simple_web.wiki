Goods resetful接口例子

查询：
curl -XGET http://127.0.0.1:8080/bytrees/goods/1

删除：
curl -XDELETE http://127.0.0.1:8080/bytrees/goods/1

新增：
curl -XPOST http://127.0.0.1:8080/bytrees/goods -d "name=new goods"

更新：
curl -XPUT http://127.0.0.1:8080/bytrees/goods/12 -d "name=update goods"

PS：不要用HttpServletRequest接受参数，应该用@RequestBody MultiValueMap<String,String> requestBody
可参考：https://stackoverflow.com/questions/5894270/springmvc-is-not-recognizing-request-body-parameters-if-using-put
