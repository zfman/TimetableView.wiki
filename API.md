### 属性相关API

| order       | return       | method           | meaning           |
| :-------------:| :-------------|:-------------| :-------------|
|1 |TimetableView | `setDataSource(List<SubjectBean> dataSource)` | 设置数据源|
|2 |TimetableView | setCurWeek(int curWeek) | 设置为当前周；curWeek必须大于0并小于21|
|3 |TimetableView | setCurWeek(String startTime) | 设置当前周；系统会根据开学时间startTime计算出周次，要求startTime满足`yyyy-MM-dd HH:mm:ss`模式 |
|4|int | getCurWeek() | 获取当前周|
|5 |TimetableView | setCurTerm(String curTerm) | 设置当前学期|
|6 |String | getCurTerm() | 获取当前学期|
|7 |TimetableView | setShowDashLayer(boolean isShow) | 设置是否显示虚线层|
|8|TimetableView | setMax(boolean isMax) | 设置是否开启最大节次；默认10节，最大节次12节|

### 接口相关API
| order       | return       | method           | meaning           |
| :-------------:| :-------------|:-------------| :-------------|
|1 |TimetableView | setOnSubjectItemClickListener(OnSubjectItemClickListener onSubjectItemClickListener)| 设置课表项点击事件监听器|
|2 |TimetableView | setOnSubjectBindViewListener(OnSubjectBindViewListener onSubjectBindViewListener)| 设置标题文本绑定事件监听器，指定当curWeek、curTerm、dataSource任一改变时绑定文本填充的规则|
|3 |TimetableView | setOnSubjectItemLongClickListener(OnSubjectItemLongClickListener onSubjectItemLongClickListener)| 设置课表项长按的事件监听器|

### 方法相关API
| order       | return       | method           | meaning           |
| :-------------:| :-------------|:-------------| :-------------|
|1 |TimetableView | bindTitleView(TextView titleTextView) | 绑定一个TextView；该方法应该与setOnSubjectBindViewListener(...)一同使用，当curWeek、curTerm、数据源中任一发生变化时都会同步titleTextView中的文本|
|2 |ScrollView | getScrollView()| 获取课表区域可滚动的控件|
|3 |void | notifyDataSourceChanged()| 当数据源发生变化时需要调用该方法通知UI更新|
|4 |void | showTimetableView()| 显示课表布局；在调用过该方法后需要调用一次changeWeek(...)以，否则第一周显示不出来重叠或交叉课程|
|5 |void | changeWeek(int week, boolean isCurWeek)| 切换周次；week指要切换的周次，isCurWeek指是否将第一个参数设置为当前周|

### SubjectUtils的部分方法

以下是在V1.0.1 SubjectUtils中新增的方法

| order       | return       | method           | meaning           |
| :-------------:| :-------------|:-------------| :-------------|
|1 |`List<SubjectBean>[]` | `getSubjectInitial(List<SubjectBean> dataSource`) | 获取到一周的所有课程，它是一个长度为7的数组，每个元素是一个集合，分别对应着周一-周日的所有课程|
|2 |`List<SubjectBean>` | `getTodaySubjects(List<SubjectBean> subjectBeans,int curWeek,int day)` | 获取到指定day的有课的课程，返回一个集合。subjectBeans是数据源，curWeek是当前周，day是指星期，0为星期一。。6为周日|
|3 |`List<SubjectBean>` | `getTodayAllSubjects(List<SubjectBean> subjectBeans,int day`) | 获取到指定day的所有课程，返回一个集合。`subjectBeans`是数据源，`day`是指星期，0为星期一。。6为周日|