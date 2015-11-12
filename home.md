## sqlbuld 例子

1. 定义Po类（集成AbstractPo或实现Table接口）
```java
public class PersonPo implements Table{

	private static final String TABLE_NAME = "person";


	public static final Field<String> name = FieldFactory.create(TABLE_NAME, "name", String.class);
	public static final Field<String> email = FieldFactory.create(TABLE_NAME, "email", String.class);
	public static final Field<String> phone = FieldFactory.create(TABLE_NAME, "phone", String.class);
	public static final Field<Integer> age = FieldFactory.create(TABLE_NAME, "age", Integer.class);


	public static final Field<?>[] all = new Field[]{
			name,
			email,
			phone,
			age
	};

	public String getName () {
		return TABLE_NAME;
	}
}
```
2. select 查询
```java

```