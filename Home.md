```
7接口设计
7.1用户界面
Host : www.shanbay.com/customer

7.1.1 餐厅列表页面
7.1.1.1 获取页面
URL : /customer/index
实现方式 : get
模板变量 :
issigned:Boolean变量
customer:单个costumer对象(在issigned为True时存在)
restaurants["open"]:所有正在营业中restaurant对象列表
restaurants["close"]:所有正在休业中restaurant对象列表

7.1.2 登录注册页面
7.1.2.1 获取页面
URL : /customer/sign
实现方式 : get

7.1.2.2 登录
URL : /customer/signIn
实现方式 : post(ajax)
数据格式 : json
传入参数 : 
phone
password
传出参数:
result:{"success","fail"}

7.1.2.3 注册
URL : /customer/signUp
实现方式 : post(ajax)
数据格式 : json
备注 : 
请在提交前做参数合法性验证
传入参数 : 
phone
password
传出参数 :
result:{"success","fail"}

7.1.2.4 电话号码查重
URL : /customer/checkPhone
实现方式 : post(ajax)
数据格式 : json
传入参数 :
phone
传出参数 :
result:{"success","fail"}

7.1.3 单个商家页面
7.1.3.1 获取页面
URL : /customer/restaurant
实现方式 : get
传入参数 : 
rest_id
备注 :
生成url格式如 /restaurant?rest_id=5
在当前页面使用cookie实现购物车功能，可以在页面加载后用js加载购物车内容
模板变量 :
issigned:Boolean变量
costumer:单个customer对象(在issigned为True时存在)
restaurant:当前餐厅对象
dishes:当前餐厅所有菜品对象

7.1.3.2 创建订单
URL : /customer/createOrder
实现方式 : post(ajax)
数据格式 : json
备注：
	成功时可将cookie中对应餐厅的购物车清空
传入参数:
rest_id
order_dishes[number][{"dish_id","dish_num"}] 
传出参数:
result : {"success","notsigned"}
order_id

7.1.4 订单确认页面
7.1.4.1 获取页面
URL : /customer/checkorder
实现方式 : get
传入参数:
order_id
备注：
生成url格式如 /checkorder?order_id=3

模板变量:
customer:单个customer对象
order:单个订单对象
order_dishes:订单下菜品对象
addresses:收货地址列表（已过滤删除的）

7.1.4.2 提交订单（确认收货地址）
URL : /customer/submitOrder
实现方式 : post(ajax)
数据格式 : json
备注 : 成功时可调用支付宝api，暂缺
传入参数 :
order_id
address_id
传出参数 :
result : {"success","fail"}

7.1.4.3收货地址管理
URL : /customer/manageAddress
实现方式 : post(ajax)
数据格式 : json
备注 :
	一个新的收货地址被添加时会被自动置为默认地址
"update"方法暂不实现
传入参数:
type : {"new","update","delete","default"}
address_id : "update"、"delete"和"default"时提供
name : "new"时必填，"update"时可选（为空代表不变）
phone : "new"时必填，"update"时可选（为空代表不变）
address : "new"时必填，"update"时可选（为空代表不变）
传出参数:
result:{"success","fail"}
address_id: 类型为new时返回

7.1.5搜索结果页面
7.1.5.1获取页面
URL :/customer/search
实现方式: get
备注：
搜索结果只包含完全包含这个字符串的商家或者菜品
传入参数: 
queryString
模板变量
issigned:Boolean变量
user:单个user对象(在issigned为True时存在)
restaurants:满足要求的商家列表
dishes:满足要求的菜品列表

7.1.6用户个人页面
7.1.6.1获取页面
URL : /customer/profile
实现方式 : get
模板变量 :
customer:单个用户的对象
orders:该用户所有订单的对象
order_dishes[order_id]:针对每个订单id索引的订单菜品对象列表
addresses:该用户所有收货地址（已过滤删除的）

7.1.6.2 修改密码
URL : /customer/updatePasswd
实现方式 : post(ajax)
数据格式 : json	
传入参数 :
old_password
new_password
传出参数 :
result:{"success","fail"}

7.1.6.3 管理收货地址
（见7.1.4.3）

7.1.6.4 取消未付款订单
URL: /customer/cancelOrder
实现方式 : post(ajax)
数据格式 : json
传入参数:
order_id
传出参数:
result:{"success","fail"}

7.1.6.5 确认收货&评价订单
URL : /customer/comment
实现方式 : post(ajax)
数据格式 : json
传入参数 :
order_id
order_dishes[number][{"order_dish_id","grade","comment"}]
传出参数 :
result:{"success","fail"}

7.1.6.6 登出账户
URL : /customer/logout
实现方式 : post(ajax)
数据格式 : json
备注:
	登出成功时可跳转到首页，此方法在所有登陆的页面都可以调用
传出参数 :
result:{"success","fail"}

7.2商家界面
Host : www.shanbay.com/restaurant

7.2.1 登录注册页面
7.2.1.1 获取页面
URL : /restaurant/sign
实现方式 : get

7.2.1.2 登录
URL : /restaurant/signIn
实现方式 : post(ajax)
数据格式 : json
传入参数 : 
phone
password
传出参数:
result:{"success","fail"}

7.2.1.3 注册
URL : /restaurant/signUp
实现方式 : post(ajax)
数据格式 : json
备注 : 
请在提交前做参数合法性验证
传入参数 : 
phone
password
restaurant_name
introduction
address
//classification
传出参数 :
result:{"success","fail"}

7.2.1.4 电话号码查重
URL : /restaurant/checkPhone
实现方式 : post(ajax)
数据格式 : json
传入参数 :
phone
传出参数 :
result:{"success","fail"}

7.2.1.5 餐厅姓名查重
URL : /restaurant/checkName
实现方式 : post(ajax)
数据格式 : json
传入参数 :
restaurant_name
传出参数 :
result:{"success","fail"}

7.2.2 商家管理页面
7.2.2.1 获取页面
URL : /restaurant/manage
实现方式 : get
模板变量 : 
restaurant:单个餐厅对象
dishes:该餐厅的菜品对象列表

7.2.2.2 修改商家信息
URL : /restaurant/updateInformation
实现方式 : post(ajax)
数据格式 : json
备注:
以下参数均为可选参数，为空时代表不修改
传入参数 :
restaurant_name
phone
introduction
address
//classification
传出参数 :
result:{"success","fail"}

7.2.2.3 修改商家密码
URL : /restaurant/changePasswd
实现方式 : post(ajax)
数据格式 : json
传入参数:
old_password
new_password
传出参数:
result:{"success","fail"}


7.2.2.4 修改营业状态
URL : /restaurant/changeStatus
实现方式 : post(ajax)
数据格式 : json
传入参数:
type:{"open","close"}
传出参数:
result:{"success","fail"}

7.2.2.5 菜品管理
URL : /restaurant/manageDish
实现方式 : post(ajax)
数据格式 : json
传入参数:
type:{"new","update","delete"}
dish_id : "update"和"delete"时必须
name : "new"时必须
price : "new"时必须,"update"时可选
introduction : "new"时必须，"update"时可选
传出参数:
result:{"success","fail"}
dish_id:当请求为new时返回

7.2.2.6 获取未完成订单
URL : /restaurant/pollOrder
实现方式 : post(ajax)
数据格式 : json
备注 :
	可以在页面设置定时任务，每过半分钟poll一次
	此处应只获取待接订单和待配送订单
传出参数:
result:{"success","fail"}
orders[number][{"order_id","order_status","address","phone","name","dish"[number]{"dish_name","dish_num"}}]

7.2.2.7 查询流水
URL : /restaurant/queryOrder
实现方式 : post(ajax)
数据格式 : json
传入参数:
start_date:
stop_date:
传出参数:
result:{"success","fail"}
total
dishes[number]{"dish_name","dish_num"}

7.2.2.8 更改订单状态
URL : /restaurant/changeOrderStatus
实现方式 : post(ajax)
数据格式 : json
传入参数:
order_id
type:{"accept","sendout"}
传出参数:
result:{"success","fail"}

7.2.2.9 登出账户
URL : /restaurant/logout
实现方式 : post(ajax)
数据格式 : json
传出参数:
result:{"success","fail"}

7.3 常量定义
7.3.1 用户状态定义
status ={
NORMAL=0; 正常状态
FROZEN=1; 冻结状态
}
7.3.2商家状态定义
status={
UNCERTIFIED=0; 未认证的
OPENING=1; 营业中的
CLOSED=2; 休业中的
FROZEN=3; 冻结的
}
7.3.3 订单状态定义
status={
UNCERTAIN=0; 未确认的
CERTAIN=1; 已确认的（未付款的）
PAYED=2; 已付款的(商家待接单的)
ACCEPTED=3; 商家已接单的
SENT=4; 已送出的
FINISHED=5; 已完成的
CANCELLED=6; 已取消的
}
```