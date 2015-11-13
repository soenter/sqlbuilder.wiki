## sqlbuld 例子
#### 1.1 定义表结构
```sql
create table person(
    name        nvarchar(50),
    email       varchar(100),
    phone       varchar(20),
    age         int
)
```
#### 1.2 定义Po类（集成AbstractPo或实现Table接口）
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
#### 2.1 select 条件 + order by 查询<br/>
  sql 查询语句
```sql
select * from person 
where name = 'tom'
and (age = '23' or email like 'tom@%')
order by name desc, age asc
```
 sqlbuild 查询编码
```java
Builder builder = BuilderFactory.create()
		.select(PersonPo.all)
		.from(PersonPo.class)
		.where(PersonPo.name.eq("tom"))
		.and()
		.ls(PersonPo.age.eq(23)).or(PersonPo.email.llk("tom@"))
			.or(PersonPo.phone.ne("13500000000"))
		.rs()
		.orderBy(
				PersonPo.name.desc(),
				PersonPo.age.asc()
		);

BuildResult result = builder.build();
System.out.println(result.getSql());
PersonPo po = dao.queryForPo(result, new PersonPo());

if(po.isEmpty()){
	//处理空值，注意：不要判断null，因为传入 dao 的 new PersonPo() 不会为null
}
System.out.println("----------------直接取值------------------");
System.out.println("name:" + po.getValue(PersonPo.name));
System.out.println("email:" + po.getValue(PersonPo.email));

System.out.println("----------------遍历值------------------");
Iterator<Map.Entry<Field<?>, Object>> it = po.iterator();
while (it.hasNext()){
	Map.Entry<Field<?>, Object> entry = it.next();
	System.out.println(entry.getKey().getName() + ":" + entry.getValue());
}
```

#### 2.2 select + group by 查询<br/>
  sql 查询语句
```sql
select name, count(1) as count, max(age) as age
from person
groug by name
```
 sqlbuild 查询编码
```java
Builder builder = BuilderFactory.create()
		.select(PersonPo.name)
		.func("count(1)").as("count", Integer.class).comma()
		.func("max").ls().args(PersonPo.age).rs().as(PersonPo.age)
		.from(PersonPo.class)
		.groupBy(PersonPo.name);

BuildResult result = builder.build();
System.out.println(result.getSql());
PersonPo po = dao.queryForPo(result, new PersonPo());

if(po.isEmpty()){
	//处理空值，注意：不要判断null，因为传入 dao 的 new PersonPo() 不会为null
}
System.out.println("----------------直接取值------------------");
System.out.println("name:" + po.getValue(PersonPo.name));
System.out.println("count:" + po.getValue("count", Integer.class));
System.out.println("age:" + po.getValue(PersonPo.age));

System.out.println("----------------遍历值------------------");
Iterator<Map.Entry<Field<?>, Object>> it = po.iterator();
while (it.hasNext()){
	Map.Entry<Field<?>, Object> entry = it.next();
	System.out.println(entry.getKey().getName() + ":" + entry.getValue());
}
```
