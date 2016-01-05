# sqlbuld 例子
## 目录
* [1.1 定义表结构](http://172.28.250.84/abacus/sqlbuild/wikis/home#11-%E5%AE%9A%E4%B9%89%E8%A1%A8%E7%BB%93%E6%9E%84)
* [1.2 定义Po类](http://172.28.250.84/abacus/sqlbuild/wikis/home#12-%E5%AE%9A%E4%B9%89po%E7%B1%BB%E7%BB%A7%E6%89%BFabstractpo%E6%88%96%E5%AE%9E%E7%8E%B0table%E6%8E%A5%E5%8F%A3)
#### 1.1 定义表结构
```sql
create table person(
    name        varchar(50),
    email       varchar(100),
    phone       varchar(20),
    age         int
)
```
#### 1.2 定义Po类（继承AbstractPo或实现Table接口）
```java
public class PersonPo extends AbstractPo{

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
and (age = '23' or email like 'tom@%' or phone <> '13500000000') and rownum <= 1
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
		.and().rownum(1)//"rownum <= 1" 只取一条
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
		.select(PersonPo.name).comma()
		.func("count(1)").as("count", Integer.class).comma()
		.func("max").ls().args(PersonPo.age).rs().as(PersonPo.age)
		.from(PersonPo.class)
		.groupBy(PersonPo.name);

BuildResult result = builder.build();
System.out.println(result.getSql());
List<PersonPo> pos = dao.queryForPoList(result, PersonPo.class);


if(pos == null || pos.size() == 0){
	//处理空值，注意：可以判断 null，因为传入的是 PersonPo.class
	System.out.println("没有查询到结果");
	return;
}
for(PersonPo po: pos){
	System.out.println("----------------取值------------------");
	System.out.println("name:" + po.getValue(PersonPo.name));
	System.out.println("count:" + po.getValue("count", Integer.class));
	System.out.println("age:" + po.getValue(PersonPo.age));
}
```
#### 2.3 insert <br/>
  sql 语句
```sql
insert person(name, email, phone, age) values('tom', 'tom@xx.com','13500000000', 22)
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.insert(PersonPo.class, new Setter[]{
				PersonPo.name.eq("tom"),
				PersonPo.email.eq("tom@xx.com"),
				PersonPo.phone.eq("13500000000"),
				PersonPo.age.eq(22)
		});

BuildResult result = builder.build();
System.out.println(result.getSql());
int num = dao.insert(result);
System.out.println("插入条数：" + num);
```
#### 2.3.1 insert by po <br/>
  sql 语句
```sql
insert person(name, email, phone, age) values('tom3', 'tom3@xx.com','13500000003', 22)
```
 sqlbuild 编码
```java
PersonPo po = new PersonPo();
po.setValue(PersonPo.name, "tom3");
po.setValue(PersonPo.email, "tom3@xx.com");
po.setValue(PersonPo.phone, "15000000003");
po.setValue(PersonPo.age, 22);

int num = dao.insert(po);
System.out.println("插入条数：" + num);
```
#### 2.4 update <br/>
  sql 语句
```sql
update person set phone = '13500000001', age = 23 where name = 'tom'
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.update(PersonPo.class)
		.set(new Setter[]{
				PersonPo.phone.eq("13500000001"),
				PersonPo.age.eq(23)
		})
		.where(PersonPo.name.eq("tom"));

BuildResult result = builder.build();
System.out.println(result.getSql());
int num = dao.update(result);
System.out.println("更新条数：" + num);
```
#### 2.5 upsert for oracle（update 或 insert） <br/>
  sql 语句
```sql
merge into person 
using (select 'tom' name, 'tom2@xx.com' email, '13500000002' phone, 24 age from dual) incoming
on (person.name = incoming.name) 
when matched then 
	update set person.email  = incoming.email, person.phone  = incoming.phone, person.age  = incoming.age 
when not matched then 
	insert (person.phone, person.name, person.age, person.email) values (incoming.phone, incoming.name, incoming.age, incoming.email)
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.upsertOracle(PersonPo.class, new Setter[]{
				PersonPo.email.eq("tom2@xx.com"),
				PersonPo.phone.eq("13500000002"),
				PersonPo.age.eq(24)
		}, new Filter[]{
				PersonPo.name.eq("tom")
		});

BuildResult result = builder.build();
System.out.println(result.getSql());
int num = dao.update(result);
System.out.println("更新或插入条数：" + num);
```
#### 2.6 delete  <br/>
  sql 语句
```sql
delete from person where name = 'tom'
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.delete().from(PersonPo.class).where(PersonPo.name.eq("tom"));

BuildResult result = builder.build();
System.out.println(result.getSql());
int num = dao.delete(result);
System.out.println("删除条数：" + num);
```
#### 2.7 批量insert  <br/>
  sql 语句
```sql
insert person(name, email, phone, age) values(?, ?, ?, ?);
-- params: [["tom1", "tom1@xx.com", "15000000001", 22],["tom2", "tom2@xx.com", "15000000002", 22],...]
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.insert(PersonPo.class, new Setter<?>[]{
				PersonPo.name.epv(),// setter 值为空
				PersonPo.email.epv(),
				PersonPo.phone.epv(),
				PersonPo.age.epv()
		});

BuildResult result = builder.build();
System.out.println(result.getSql());

final List<PersonPo> params = new ArrayList<PersonPo>(3);

PersonPo po1 = new PersonPo();
po1.setValue(PersonPo.name, "tom1");
po1.setValue(PersonPo.email, "tom1@xx.com");
po1.setValue(PersonPo.phone, "15000000001");
po1.setValue(PersonPo.age, 22);
params.add(po1);
PersonPo po2 = new PersonPo();
po2.setValue(PersonPo.name, "tom2");
po2.setValue(PersonPo.email, "tom2@xx.com");
po2.setValue(PersonPo.phone, "15000000002");
po2.setValue(PersonPo.age, 22);
params.add(po2);


System.out.println("----------------方式1------------------");
int[] nums = dao.batchUpdate(result, params);
System.out.println("批量返回值：" + Arrays.toString(nums));

System.out.println("----------------方式2------------------");
nums = dao.batchUpdate(result, new BatchPoGetter() {
	public PersonPo getPo (int index) {
		return params.get(index);
	}

	public int getBatchSize () {
		return params.size();
	}
});
System.out.println("批量返回值：" + Arrays.toString(nums));
```
#### 2.8 批量update  <br/>
  sql 语句
```sql
update person set email = ?, phone = ?, age = ? where name = ?;
-- params: [["tom1@xx.com", "15000000001", 22, "tom1"],["tom2@xx.com", "15000000002", 22, "tom2"],...]
```
 sqlbuild 编码
```java
Builder builder = BuilderFactory.create()
		.update(PersonPo.class)
		.set(new Setter<?>[]{
				PersonPo.email.epv(),
				PersonPo.phone.epv(),
				PersonPo.age.epv()
		})
		.where(PersonPo.name.epv());// filter 值为空

BuildResult result = builder.build();
System.out.println(result.getSql());

final List<PersonPo> params = new ArrayList<PersonPo>(3);

PersonPo po1 = new PersonPo();
po1.setValue(PersonPo.name, "tom1");
po1.setValue(PersonPo.email, "tom1@xx.com");
po1.setValue(PersonPo.phone, "15000000001");
po1.setValue(PersonPo.age, 22);
params.add(po1);
PersonPo po2 = new PersonPo();
po2.setValue(PersonPo.name, "tom2");
po2.setValue(PersonPo.email, "tom2@xx.com");
po2.setValue(PersonPo.phone, "15000000002");
po2.setValue(PersonPo.age, 22);
params.add(po2);


System.out.println("----------------方式1------------------");
int[] nums = dao.batchUpdate(result, params);
System.out.println("批量返回值：" + Arrays.toString(nums));

System.out.println("----------------方式2------------------");
nums = dao.batchUpdate(result, new BatchPoGetter() {
	public PersonPo getPo (int index) {
		return params.get(index);
	}

	public int getBatchSize () {
		return params.size();
	}
});
System.out.println("批量返回值：" + Arrays.toString(nums));
```
#### 2.9 is null or is not null  <br/>
  sql 语句
```sql
select name, age
from person
where name is not null and email is null
groug by name
```
 sqlbuild 编码
```java
Builder builder = BSQL
		.select(PersonPo.name, PersonPo.age)
		.from(PersonPo.class)
		.where(PersonPo.name.isNotNull())
		.and(PersonPo.email.isNull());

BuildResult result = builder.build();
System.out.println(result.getSql());
List<PersonPo> pos = dao.queryForPoList(result, PersonPo.class);


if(pos == null || pos.size() == 0){
	//处理空值，注意：可以判断 null，因为传入的是 PersonPo.class
	System.out.println("没有查询到结果");
	return;
}
for(PersonPo po: pos){
	System.out.println("----------------取值------------------");
	System.out.println("name:" + po.getValue(PersonPo.name));
	System.out.println("count:" + po.getValue("count", Integer.class));
	System.out.println("age:" + po.getValue(PersonPo.age));
}
```
#### 2.10 select field join field  <br/>
  sql 语句
```sql
select name || '_' || email, age + age as age, age + age as age1
from person
```
 sqlbuild 编码
```java
Builder builder = BSQL
		.select(
				PersonPo.name.join(" || '_' || ", PersonPo.email),
				PersonPo.age.join("+", PersonPo.age),
				PersonPo.age.plus(PersonPo.age).as("age1", Integer.class)
		)
		.from(PersonPo.class);

BuildResult result = builder.build();
System.out.println(result.getSql());
List<PersonPo> pos = dao.queryForPoList(result, PersonPo.class);

if(pos == null || pos.size() == 0){
	//处理空值，注意：可以判断 null，因为传入的是 PersonPo.class
	System.out.println("没有查询到结果");
	return;
}
for(PersonPo po: pos){
	System.out.println("----------------取值------------------");
	System.out.println("name:" + po.getValue(PersonPo.name));
	System.out.println("age1:" + po.getValue(PersonPo.age));
	System.out.println("age2:" + po.getValue("age1", Integer.class));
}
```
#### 2.x select + join （待补）<br/>
#### 2.x 分页 （待补）<br/>

## 代码生成工具
使用前必须开启“宏”功能，WPS默认不启用宏，要启用宏必须安装vba
* [vba下载地址](http://pan.baidu.com/s/1o68cy6I)，提取密码：gb6n
* [代码生成下载地址](http://172.28.250.84/abacus/sqlbuild/raw/v0.2.0/%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90-v0.2.xls)