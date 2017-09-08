[链接](http://www.pclcn.org/study/shownews.php?lang=cn&id=161)
# CloudViewer
仅仅是简单的显示点云，可以使用CloudViewer类。这个类非常简单易用。但要注意，它**不是线程安全**的。如果要用于多线程，还要参考PCLVisualizer

# PCLVisualizer
１　`viewer->addPointCloud<pcl::PointXYZ> (cloud, "sample cloud");`
这是最重要的一行，我们将点云添加到视窗对象中，并定义一个唯一的字符串作为ID号，利用此字符串保证在其他成员方法中也能标识引用该点云，多次调用addPointCloud()，可以实现多个点云的添加，每调用一次就创建一个新的ID号，如果想更新一个已经显示的点云，用户必须先调用removePointCloud()，并提供需要更新的点云的ID号。（注：PCL 的1.1及以上版本提供一个**新的API，updatePointCloud()**，通过该接口，不必手动调用removePointCloud()，就可实现点云的更新）。
_注意：点云是有ＩＤ号的_

[官网学习教程](http://www.pclcn.org/study/news.php?lang=cn&class1=85&class2=102&class3=105&page=4)