
# 去中心化交易所接口文档

## 说明
- geex-caller : 调用者账户名称
- GXC 公信核心资产 资产id 1
- GTC 举例交易资产 资产id 88
- @payable : 可以支付资产,合约会判断支付的资产是否符合要求,针对当前合约是必须支付资产的
## 接口列举    
    @payable
    void pdsellorder(int64_t price, uint64_t core_asset_id);

    @payable
    void pdbuyorder(contract_asset quantity, int64_t price);
    
    @payable
    void cancelorder(uint8_t type, uint64_t id);

    @payable
    void mpbuy(uint64_t quantity_asset_id);

    @payable
    void mpsell(uint64_t core_asset_id);
    
## 详解接口说明
    
### 挂卖单  
    @payable
    void pdsellorder(int64_t price, uint64_t core_asset_id);
#### 功能说明 
    用户挂卖单,用于用户出售自己的资产
#### 参数说明
- price : 出售价格 . eg 50000 ,代表0.5GXC可以买1个CoreCoin
- core_asset_id : 出售资产获取的资产类型
---
- 调用方式

    
    eg: 挂一个以 0.5GXC/GTC 的价格出售2个GTC的卖单 
    call_contract geex-caller geex {"amount":200000,"asset_id":1.3.88} pdsellorder "{\"price\": 50000, \"core_asset_id\":1}" GXS true

### 挂买单  
    @payable
    void pdbuyorder(contract_asset quantity, int64_t price);
#### 功能说明 
    用户挂买单,用户用户购买别人的资产
#### 参数说明
- quantity : 购买的资产类型,和资产数量
- price : 购买价格
---
- 调用方式


    eg: 挂一个以 0.5GXC/GTC 的价格购买2个GTC的买单
    call_contract geex-caller geex {"amount":1000000,"asset_id":1.3.1} pdbuyorder "{ \"quantity\": {\"asset_id\": 88, \"amount\":200000},\"price\": 500000}" GXS true
    
    
### 取消挂单 
    @payable
    void cancelorder(uint8_t type, uint64_t id);
#### 功能说明 
    取消挂单
#### 参数说明
- type : 1 买单, 2 卖单
- id : 挂单id
---
- 调用方式
    
    
    eg: 取消id为1的买单
    call_contract geex-caller geex null cancelorder "{\"type\":1, \"id\":0}" GXC true
    
### 市价买入  
    @payable
    void mpbuy(uint64_t quantity_asset_id);
#### 功能说明 
    用于用户按照市价最大程度的购买资产.当前购买时候未花费完的资产会退回
#### 参数说明
- quantity_asset_id : 你需要购买的资产的资产id
---
    
- 调用方式

    
    eg: 用90GXC去购买当前能买的GTC
    call_contract geex-caller geex {"amount":9000000,"asset_id":1.3.1} mpbuy "{\"quantity_asset_id\": 88}" GXS true

### 市价卖出  
    @payable
    void mpsell(uint64_t core_asset_id);
#### 功能说明 
    用于用户按照市价卖出自己的资产,当前执行结束未卖出的资产会退回
#### 参数说明
- core_asset_id : 卖出资产获取的资产类型
---
- 调用方式


    eg: 市价卖出90GTC
    call_contract geex-caller geex  {"amount":9000000,"asset_id":1.3.88} mpsell "{\"core_asset_id\":1}" GXS true