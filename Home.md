Welcome to the UE_MenuSystem wiki!

## Day 1 (2025-07-16)

今天制作的内容时使用onlinesubsystem，我理解的onlinesubsystem是UE提供的一个中间件，用于方便和steam等平台对接的。

值的注意的是IOnlineSessionPtr这个东西实际上是个别名，是TSharedPtr<IOnlineSession, ESPMode::ThreadSafe>的别名，这个在UE5.5的时候是默认的，但UE5.0的时候可能不是注意区分

## Day 2 (2025-07-17)
今天学习的是创建Session

首先在头文件里添加了BullprintCallable函数CreateGameSession，然后让蓝图里面设置敲1键触发

然后定义了一个FOnCreateSessionCompleteDelegate 变量，这个变量是个委托变量，在构造函数的时候就对这个变量初始化，调FOnCreateSessionCompleteDelegate::CreateUObject创建然后赋值。传入回调函数OnCreateSessionComplete

问题1：FOnCreateSessionCompleteDelegate即使变量类型，又可以通过FOnCreateSessionCompleteDelegate::CreateUObject创建这个类型的变量

​​FOnCreateSessionCompleteDelegate 的双重角色​​

✅ ​​类型声明​​：定义委托签名（如 void(FName, bool)）。

✅ ​​工厂方法​​：通过静态方法 CreateUObject 生成委托实例，绑定到特定对象的成员函数。

问题2:CreateUObject接受的回调函数现在是&ThisClass::xxx, 能不能直接&xxx

​​&ThisClass::xxx vs &xxx​​

❌ ​​不可用 &xxx​​：成员函数指针必须通过类限定符（&ThisClass::OnCreateSessionComplete）指定上下文。

✅ ​​原因​​：编译器需明确函数所属的类（否则无法解析 this 指针）。

然后定义CreateGameSession，首先将委托加到OnlineSessionInterface里面
OnlineSessionInterface->AddOnCreateSessionCompleteDelegate_Handle(CreateSessionCompleteDelegate);

问题3：为什么这么绕，不可以直接OnlineSessionInterface->AddCreateSessionCallBack(CallBack)直接就是CallBack函数吗,为什么硬要加一层委托，然后再把回调函数塞到委托里面

为何不直接传递回调函数？​​

UE 委托系统通过多层抽象实现以下功能：

​​解耦​​：会话接口不依赖具体对象的生命周期。

​​多播支持​​：允许多个监听者（如同时处理创建成功/失败日志）。

​​安全销毁​​：委托自动解除绑定，避免悬空指针。
```
// 底层实现示例（简化）
void UOnlineSession::CreateSession(...) {
    // 内部保存委托列表
    TArray<FOnCreateSessionCompleteDelegate> Listeners;
    // 完成后触发所有监听者
    for (auto& Delegate : Listeners) Delegate.Execute(SessionName, bSuccess);
}
```

最后创建这里面先用GetNamedSession判断有没有Session，有就销毁，没有就创建。最后调用CreateSession创建。

这里需要注意的是，用的是Steam，所以需要SessionSettings->bUseLobbiesIfAvailable = true;一定要用Steam的大厅

## Day 5 (2025-07-22)
### UE5.5 + Steam OSS 联机“踩坑”备忘

> 连续折腾几天终于全线跑通，把关键坑点一次性梳理，避免后来者重蹈覆辙。

---

#### 1. 地图缺失 —— 打包后场景“消失”
| 现象 | 原因 | 解决办法 |
|---|---|---|
| 打包后的 exe 打开是默认地图，或者黑屏 | 只把地图保存在 Content 里，却没告诉打包器 | **Edit → Project Settings → Packaging → List of maps to include in a packaged build** 把实际用到的所有地图加进来 |

> 地图不在该列表里，Cook 阶段直接跳过，最终包里根本没有对应 `.umap` 与资源，运行时自然加载不到。

---

#### 2. 单机只能开一个 Steam 会话
| 现象 | 原因 | 解决办法 |
|---|---|---|
| 同一台电脑开两个客户端，第二个永远搜不到房 | Steam 客户端进程与 GameOverlay 只能绑定一次 | **两台物理机** 各登录一个 **独立 Steam 账号** |

> Steam 的 `ISteamMatchmaking` 接口是 **进程级单例**，同一账号再开第二个进程时，旧会话会被自动销毁。

---

#### 3. 防火墙别乱关
| 现象 | 原因 | 解决办法 |
|---|---|---|
| 把 Windows 防火墙“专用网络”全关后，Lobby 反而搜不到 | Steam P2P **依赖防火墙白名单**（UDP 3478/4379/270xx） | 重新启用防火墙，手动把游戏 exe 和 Steam 加入允许列表 |

> 关闭防火墙会 **破坏 Steam 的端口绑定/ICE 打洞**，导致内网广播失败或中继无法建立。

---

#### 4. 关闭 LAN，强制 Steam Lobby
| 必须同时设置 |
|---|
| `SessionSearch->bIsLanQuery = false` |
| `SessionSettings->bIsLANMatch = false` |

> 两个开关只要有一个为 true，UE 就会走传统 LAN 广播，Steam Lobby 完全失效。

---

#### 5. 让 Steam 走 Lobby 的**双保险**
| 必须同时设置 |
|---|
| `SessionSettings->bUsesPresence = true` |
| `SessionSettings->bUseLobbiesIfAvailable = true` |

> 从 UE5.5 开始，这两个字段 **必须相等**，否则 `JoinSession` 会直接失败且不回调。

---

#### 6. 委托注册只跑一次
| 错误写法 | 正确写法 |
|---|---|
| 在按钮点击里每次都 `AddOn...Delegate_Handle(...)` | 在 `Init/BeginPlay` 里 **一次性绑定**：<br>`Handle = OnlineSessionInterface->AddOn...Delegate_Handle(Delegate);` |

> 重复注册会导致 **一次结果触发 N 次回调**，轻则重复逻辑，重则野指针崩溃。

---

#### 7. `FindSession` 后还需**二次补正**
```cpp
for (auto& Result : SessionSearch->SearchResults) {
    Result.Session.SessionSettings.bUsesPresence        = true;
    Result.Session.SessionSettings.bUseLobbiesIfAvailable = true;
}
UE5.5 的 FindSessions 会把 bUseLobbiesIfAvailable 错误地设为 false，导致 看得到却 Join 不进；手动重置即可。
```

## Day 6(2025-07-24)
今天稍微推进了一点，创建了一个插件，以及增加了一个GameSubsystem的类

## Day 7(2025-07-29)
今天给上面添加的插件增加了对session的操作，生成了委托和句柄，准备好了回调函数和触发函数

## Day 8(2025-07-30)
今天新增了点击按钮的CreateSession相关逻辑，这里有个要记录的点，UE5.1后没有了OnLevelRemovedFromWorld ，替代的是NativeDestruct

## Day 9(2025-08-04)
今天新增了自己的dynamic回调注册和广播触发

## Day 10(2025-08-07)
今天完成了findsession，joinsession以及对应的委托回调处理

记录一个点

委托声明中

DECLARE_DYNAMIC_MULTICAST_DELEGATE_

DECLARE_MULTICAST_DELEGATE_

都可以声明委托，做后续的回调注册和调用

但DECLARE_DYNAMIC_MULTICAST_DELEGATE_ 配置的参数只能是UE支持的反射类型的，也就是用UENUM修饰的，或者是bool之类的已经自带的

同时这种声明所注册的函数需要用UFUNCTION修饰

DECLARE_DYNAMIC_MULTICAST_DELEGATE 的参数类型则不限，但它的回调函数是通过AddUObject加入的