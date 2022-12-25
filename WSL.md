# WSL固定IP
1. Window开启Hype-V功能，打开Hyper-V管理器，进入虚拟交换机管理器，创建一个外部虚拟交换机WSL Switch，选择外部网络。
2. Window用户目录下创建.wslconfig，增加配置如下：
   ```
   [wsl2]
   networkingMode=bridged # 桥接模式
   vmSwitch=WSL Switch # 交换机名称
   ipv6=true # 是否开启支持IP6
   ```