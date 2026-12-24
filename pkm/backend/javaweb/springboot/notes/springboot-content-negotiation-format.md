---
pkm_id: "n_1a2a693ee84"
title:
tags:
date:
comment:
---

# 内容协商时，优先考虑请求参数format方式。

spring.mvc.contentnegotiation.favor-parameter=true

```

测试：

![1765110575841-9db9f89d-a913-4802-963c-244df980dd33.png](../assets/1765110575841-9db9f89d-a913-4802-963c-244df980dd33.png)

![1765110605566-dd3c535b-61b5-4006-b875-0cadaae5a06e.png](../assets/1765110605566-dd3c535b-61b5-4006-b875-0cadaae5a06e.png)

可以看到，现在SpringBoot已经优先考虑使用`请求参数format`方式了。

当然，请求参数的名字可以不使用`format`吗？支持定制化吗？答案是支持的，例如你希望请求参数的名字为`type`，可以做如下配置：

```properties
