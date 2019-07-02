Welcome to the bili2.0 wiki!  
1. user.py 是 user，每个 user 拥有一个 web_session，里面实现底层的网络请求
1. notifier.py 是观察者模式，外界通过调用 notifier.py 函数来调用 user 的 exec_func 函数，把 user 写入请求参数群内，然后 task 的执行函数接受带有某个具体 user 的参数，执行相应动作
1. bili_sched.py 通过使用 [schedule](https://github.com/dbader/schedule)，对定时任务进行定时击发，且误差很小（应该 1 秒以内）
1. json_rsp_ctrl.py 通过使用 [pampy](https://github.com/santinic/pampy)，模糊匹配网络请求的返回值，对 cookie 过期、b 站网络繁忙等情况进行分辨
1. 
