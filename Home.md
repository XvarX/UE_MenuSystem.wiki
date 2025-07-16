Welcome to the UE_MenuSystem wiki!

Day 1 (2025-07-16)

今天制作的内容时使用onlinesubsystem，我理解的onlinesubsystem是UE提供的一个中间件，用于方便和steam等平台对接的。

值的注意的是IOnlineSessionPtr这个东西实际上是个别名，是TSharedPtr<IOnlineSession, ESPMode::ThreadSafe>的别名，这个在UE5.5的时候是默认的，但UE5.0的时候可能不是注意区分
