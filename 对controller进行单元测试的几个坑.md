### GET请求

对于GET请求，后端通过`@RequestParam`进行接收的参数，通过`param()`方法在模拟的请求中填入参数:

Example:

```java
    @Test
    @DisplayName("发送验证码时，发送正确的邮箱")
    void shouldSendCorrectEmailWhenSendCheckCode() throws Exception{
        ResultActions perform = mockMvc.perform(get("/customer/check-code").
                param("email", "852092786@qq.com"));
        perform.andExpect(status().isOk());
        perform.andExpect(jsonPath("$.message").value("success"));
        verify(customerService, times(1))
                        .sendCheckCode("852092786@qq.com");

    }
```



### POST请求

POST请求参数为JSON，后端通过`@RequestBody`进行接收。这种参数需要在模拟请求中通过`contentType()`方法指定请求参数的类型，同时参数内容需要通过`content()`方法指定，`content()`的参数是一个JSON字符串。可以通过`JSON.toJSONString()`方法(位于新添加的fastjson依赖中)将Java对象转成JSON字符串:

Example: 

```java
    @Test
    @DisplayName("注册时，注册正确的用户")
    void shouldRegisterCorrectUser() throws Exception{
        CustomerRequest customerRequest = CustomerRequest.builder()
                .email("852092786@qq.com").userName("root")
                .password("123456").checkCode("123456").build();
      
        ResultActions perform = mockMvc.perform(post("/customer/register")
        .contentType(MediaType.APPLICATION_JSON)
        .content(JSON.toJSONString(customerRequest)));
      
        perform.andExpect(status().isOk())
                .andExpect(jsonPath("$.message").value("success"));
        verify(customerService, times(1))
                .register(customerRequest);
    }
```



### jsonPath

在上方的代码中，`perform`需要使用`jsonPath()`方法，通过jsonPath表达式才能拿到controller返回的JSON格式数据，我们项目中的ResultEntity返回时转成的JSON格式为:

```json
{
  "data": "",
  "code": "",
  "message": "" 
}
```

表达式`"$.message"`则取出的是其中`message`属性的值

具体的更多jsonPath的Example可以见：https://goessner.net/articles/JsonPath/

