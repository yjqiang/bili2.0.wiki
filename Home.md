Welcome to the bili2.0 wiki!  
1.user.py是user，里面有用户各种函数，例如抽奖、日常任务等，每个user拥有一个webhub，里面实现底层的网络请求  
2.task.py是观察者模式，外界通过调用task.py函数与调用user函数  
3.states.py的设计目的是得到user的状态，是否夜晚休眠、登陆过期等，并在user执行函数的时候，进行预处理
