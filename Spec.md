

## 使用者故事

角色:

1. Guest (訪客)
```
搜尋商品 by name or category
購物車 加入/移除/修改數量 商品
```

2. Member (消費者)
```
搜尋商品 by name or category
購物車 加入/移除/修改數量 商品
購買 (by credit card 或是 電匯)
加入/移除/修改 評價商品
從購物車成立訂單 (Checkout)
將訂單結帳付款
購買商品後,系統會發送email
取消未付款訂單
查詢過去的訂單記錄
庫存商品數量異動通知
帳號: 註冊、取消、忘記密碼、修改帳號/密碼、信箱驗證
```


3. Admin (店家)
```
搜尋商品 by name or category
新增、刪除、修改商品資訊
查看/修改/刪除訂單 (有異動會發通知Member)
管理帳號
設定商品通知
帳號: 註冊、取消、忘記密碼、修改帳號/密碼、信箱驗證
```
4. System (平台管理者)
```
搜尋商品 by name or category
管理平台
```

## todo: 
```
shipping 功能 
Member 留地址、商品運送通知、追蹤shipping 在哪
銷售圖表分析 : 了解目前訂單總數、銷售排名、已收&未收帳款
優惠券: 新增、刪除、修改優惠券，並於一載入時檢查有無過期之優惠券
Member可以將喜愛的商品加入/刪除我的最愛(下次再買清單) - option

這是 YumBlazor 發現的問題
- add cart flow when not login
- customer should cancel orders before orders are completed/canceled by admin
- remove blazor components
- validate image url when it is required
```


## 權限設計



## API



## References
[Payment System 實戰系列（二）：盤點各大支付系統（Stripe / Apple IAP / Google IAB）](https://medium.com/starbugs/payment-system-%E5%AF%A6%E6%88%B0%E7%B3%BB%E5%88%97-%E4%BA%8C-%E7%9B%A4%E9%BB%9E%E5%90%84%E5%A4%A7%E6%94%AF%E4%BB%98%E7%B3%BB%E7%B5%B1-stripe-apple-iap-google-iab-f2f5da5569b0) \
[Payment System 實戰系列（三）：開發前的共同須知](https://medium.com/starbugs/payment-system-%E5%AF%A6%E6%88%B0%E7%B3%BB%E5%88%97-%E4%B8%89-%E9%96%8B%E7%99%BC%E5%89%8D%E7%9A%84%E5%85%B1%E5%90%8C%E9%A0%88%E7%9F%A5-69666666204f)