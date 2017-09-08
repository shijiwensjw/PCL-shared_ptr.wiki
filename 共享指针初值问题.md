#  PCL编程笔记——Assertion `px != 0' failed.
## 此报错的原因是使用共享指针（智能指针）没有初始化

在使用boost库编程的时候，由于使用了未初始化的智能指针，导致出现了如下的错误：
shared_ptr Assertion px != 0 failed
仔细查看代码，找出哪个智能指针没有初始化，便可以解决这个问题。
### 例如 
`PointCloudT::Ptr cloud=boost::make_shared <PointCloudT> ();`
解决

## 我解决的方法是：

`PointCloudPtr bin_cloud(new PointCloud);`
**注意**：这里PointCloudPtr是经多次typedef定义的类型，不必在意这个。**是共享指针的结构**
