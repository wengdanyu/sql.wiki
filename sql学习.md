Welcome to the sql wiki!

# 插入数据
## 全部列插入
### 单条数据
`insert into websites values (1,2，'121')`

### 多条数据
`insert into websites values (1,2,'123'),(2,3,'456')`

## 指定列插入
`insert into websites (name,url,country) values ('121','http://sss','CN')`

# 修改数据
## 修改单列
`update website set name='hh' where country='CN'`
注意：若未指定where条件，将改变全部的数据

## 修改多列
`update website set name='hh',url='http:www.xx.com' where country='CN'`


# 查询数据
## 查询所有列数据
`select * from websites`

## 查询指定列数据
`select name,url from websites`

## 查询去重后的列数据
**和 unique 有什么不同？**
`select distinct country from websites`

## 查询并排序
`select * from websites order by name`

### 降序排序
`select * from websites order by name desc`




