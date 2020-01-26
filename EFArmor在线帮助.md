# EFArmor Version 1.5.0 标准版使用手册
## 一：软件介绍
    EFArmor是一款方便易用的文件加密软件。它使用了标准高强度加密算法和安全协议对保存在计算机中视频，
    照片等文档等进行加密保护，以防止他人随意阅读，修改和使用它们。

    EFArmor使用RSA算法作为安全密钥。它就像一把钥匙，您需要设置一个主密钥口令保护它。软件会使用密钥
    口令加密该密钥，然后保存在您本地计算机中。**出于安全考虑，EFArmor不会将保存密钥口令，您需要自己**
    **妥善的保管该口令。**

    软件使用标准的密码算法（比如：RSA, DES, 3DES, AES等）；默认情况下面使用AES算法；同时使用类似
    PGP的安全协议实现文件加密保护。
    
    目前版本（Version 1.5.0）提供如下的功能：
    * 文件浏览模块：一个直观的文件浏览界面，帮助您快速的寻找文件/文件夹。
    * 密钥管理模块：管理用于加密/解密的安全密钥。
    * 加密/解密控制面板：进行加密/解密文件操作。
    * 文件完整性检查：计算网络下载/外部设备存储的文件的校验和，以确保该文件未被篡改/损坏。

    EFArmor架构：
    * EFArmor有32位和64位两个版本；它们的功能，特性完全一致。 
    * 32位版本 – 该版本用于32位的Windows系统（比如：32位版本的Win7）。
    * 64位版本 – 该版本用于64位的Windows系统和Mac计算机中。
    EFArmor支持操作平台：
    * Windows：Windows Vista或以上平台；建议您使用Windows 10系统运行本软件。
    * Mac平台：支持最新版本 – macOS Catalina。

## 二：快速上手
    使用EFArmor加密保护您的文件是非常简单的，实际上只有三步：
    A. 设置自己的安全密钥 – 管理安全密钥
    B. 导入需要加密/解密的文件 – 导入文件
    C. 执行加密/解密操作 – 加密/解密文件
![主界面](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/main-layout.png)

### 2.1 管理安全密钥
    2.1.1 创建安全密钥：打开菜单项“工具->密钥环”
![Keyrings](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/keyring.png)

    按照界面指示填入：用户名，电子邮件，主密钥口令；选择密钥类型（RSA）和密钥长度。
    点击按钮“新建密钥”。
    例子：为Bob创建安全密钥。

![Fill fields](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/new-key.png)
![New One Key](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/new-key-ok.png)

    注意：
    * 安全密钥是根据：用户名和电子邮件来识别。
    * 用户唯一标识符（UID）是根据用户名和电子邮件生成的，它是唯一的。
    * 您可以生成多把安全密钥；但是需要使用不同的用户名+电子邮件的组合。
    * 关于密钥口令：密钥口令是您自己输入的字符串。**切记：请您牢记这个密钥口令。**
      软件本身不会保存口令。一旦遗失了该口令，使用该口令和安全密钥加密的文件将会无法被解密。
    2.2.2 删除密钥，打开菜单项“工具->密钥环”

![](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/new-key-ok.png)

    选中待删除的密钥，然后点击按钮“删除密钥”，在执行删除动作之前，密钥管理界面会弹出一个确
    认对话框，让您确认。当您选择了“确定”之后，那个选中的密钥会从密钥库中删除。
    注意：
    * 删除密钥的操作是不可逆转的：一旦密钥被删除，是无法恢复的。**执行删除密钥操作之前，请务必谨慎**。
    * 密钥被删除（比如：删除了属于Alice的密钥 - alice@demo.org），那么使用该密钥加密的文件就
      无法在解密了。
    
### 2.3 导入文件或文件夹
    2.3.1 打开菜单项：工具->加密/解密操作面板

![](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/main-layout.png)

    点击“导入文件”按钮，选择文件导入
    2.3.2 使用右键菜单--导入文件/文件夹 
    在文件选择区域，选中文件/文件夹：点击右键菜单—导入文件/文件夹。

![right-menu](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/right-menu-import.png)

    按照上述步骤完成导入操作后，导入的文件会排列右侧区域。

### 2.4 加密和解密
    完成导入文件操作后，然后点击“加密文件”或“解密文件”按钮：开始执行对应的操作。
    软件会首先弹出一个对话框：输入“主密钥口令”；一旦输入了正确的密钥口令，软件就
    加密或解密先前导入的所有文件。

![Encryption is working](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/do-encryption.png)

    **完成加密后**

![success-to-encrypt-files](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/success-to-encrypt.png)

### 2.5 计算文件完整性
    2.5.1 打开主界面的菜单，选择：工具->文件完整性
        * 选择Hash算法
        * 点击“选择文件”按钮
	* 点击“检查”按钮。
    2.5.2 使用右键菜单
        * 在文件的选择区域，用鼠标选中文件或文件夹。
        * 点击鼠标右键，在弹出的菜单项中，选择：计算文件完整性（Hash值）
    
### 2.6 偏好设置（Preference）
![preference](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/preference.png)
![preference-2](https://github.com/EFArmorSupport/EFArmor/blob/master/images/ver1.5.0/zh_CN/preference-2.png)

    2.6.1 “常规” - 调整加密参数
        * 调整加密算法和密钥长度。
         * 调整Hash检验算法。



## 三：常见问题  
## 感谢