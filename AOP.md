Spring的两大基础,依赖注入和Aspect Orientation Programming(AOP), 可以在<<Spring in Action>> 4rd版的第4章阅读关于AOP的内容.

1. AOP基础
1. 从POJO对象提取Aspect
1. @AspectJ注解的使用
1. AssetJ aspects的依赖注入

整理此文档的目标主要是想把AOP在Android开发中使用, github已经有个开源工程演示了用AOP,把给函数运行计时功能作为一个Aspect, 利用AssertJ库在一个独立的库工程里实现自定义注解@DebugTrace完成函数调用前计时开始,函数返回时停止计时, 输出消耗的时间.源码工程在[Android-AOPExample](https://github.com/android10/Android-AOPExample), 另一个可参考工程是大神JakeWharton的[hugo](https://github.com/JakeWharton/hugo)把在Debug版本里打log功能Aspect实现为自定义注解.

在Android开发里,App开发通常都涉及异步加载数据, 比如从云端服务器,从本地缓存文件或者从provider数据库, 数据加载时间长短不一,很多显示页面设计在加载时间内显示一个加载中的指示UI, 有些则不需要,只是后台悄悄加载,完成后提示给用户就好.结合目前流行的MVC或者MVP模式, 加载过程要不要显示指示UI通常在P层或者C层控制,View接口对应定义或者不定义.

我们假设有两个接口的实现需求:登录login和获取数据列表getList.前者需要传入name和password两个信息,获得含有用户id和token的Json串, 后者不需要传入信息,直接返回一个Json数组,每个数组元素是不一字符串.按设计需要login执行过程中暂时不需要转圈显示, getList过程需要转圈显示.

Presenter的伪代码如下:
class LoginPresenterImpl implement LoginPresenter {
    private LogignView loginView;
    public void login(String name, String password) {
        new LoginInteractor().login(name, password, new Callback<UserInfo>() {
            public void onCallback(UserInfo info) {
                loginView.refreshUserInfo(info);
                ......
            }
            public void onError(String error) {
                ......
            }
        });
    }
}

class GetListPresenterImpl implement GetListPresenter {
    private LoginView loginView;
    public void login(String name, String password) {
        new LoginInteractor().login(name, password, new Callback<UserInfo>() {
            public void onCallback(UserInfo info) {
                loginView.refreshUserInfo(info);
                ......
            }
            public void onError(String error) {
                ......
            }
        });
    }
}