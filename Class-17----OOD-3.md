## Builder pattern

```
public class User{
  private String firstName; //required
  private String lastName; //required
  private int age;
  private String address;
  private String phone
  private String gender;
  
  private User(Builder builder){
    this.firstName = builder.firstName;
    ...
  }

  //盒子
  public static class Builder{
    private String firstName; //required
    private String lastName; //required
    private int age = 0;
    private String address = "main street";
    private String phone = "1234"
    private String gender = "male";
    
    //"this" refer to Builder class    
    public Builder(String fn, String ln){
      this.firstName = fn;
      this.lastName = ln;
    }

    //省略getter, 不用setter
    
    //all the following methods are used to set values for optional fields
    public Builder age(int age){
      this.age = age;
      return this;
    }
    //省略其他optional filed setter
    ...
    
    public User build(){
       return new User(this);
    }
  }
}

//example
User user = new User.Builder("siyu", "tian").age(31).phone("3185149059").build();
```

> see  `HttpServer2.java` 


## factory pattern

```



```

