Random Forest（R语言）
model 生成
1、数据拆分train和test
inTrain <- createDataPartition(y=wdbc$diagnosis, p=0.8, list=F) 
y表示按字段拆分，p为训练集与测试集比例，list为T时结果为列表
> train_wdbc<- wdbc[index, ]
> test_wdbc <-wdbc[-index, ]
2、对train和test数据的lebel进行分析，通过对数据分布完成模型选择。
#训练数据集
train_split_dataset <- src_data[ splitIndex,]
prop.table(table(train_split_dataset$is_signed))
table(train_split_dataset$is_signed)
#查看训练集signed数据分布
###############
#测试数据集
test_split_dataset <- src_data[-splitIndex,]
prop.table(table(test_split_dataset$is_signed))
table(test_split_dataset$is_signed)
#查看测试集signed数据分布

3、对train和test数据进行数据平衡处理（SMOTE算法）

train_split_dataset$is_signed <- as.factor(train_split_dataset$is_signed)
train_split_dataset_smote <- SMOTE(SMOTE_formula, train_split_dataset, perc.over = 1000, perc.under=110)
train_split_dataset$is_signed <- (as.integer(train_split_dataset$is_signed )  - 1 )
table(train_split_dataset_smote$is_signed)
prop.table(table(train_split_dataset_smote$is_signed))
###test###
test_split_dataset$is_signed <- as.factor(test_split_dataset$is_signed)
test_split_dataset_smote <- SMOTE(SMOTE_formula, test_split_dataset, perc.over = 1000, perc.under=110)
test_split_dataset$is_signed <- (as.integer(test_split_dataset$is_signed)  -1  )
table(test_split_dataset_smote$is_signed)
prop.table(table(test_split_dataset_smote$is_signed))
4、Random Forest
（1）特征选择：组合特征选择
（2）随机森林的广度和深度选择，一般来说深度选择（4-8），广度一般依靠数据量的来判断


随机森林的估计过程

1）指定m值，即随机产生m个变量用于节点上的二叉树，二叉树变量的选择仍然满足节点不纯度最小原则；

2）应用Bootstrap自助法在原数据集中有放回地随机抽取k个样本集，组成k棵决策树，而对于未被抽取的样本用于单棵决策树的预测；

3）根据k个决策树组成的随机森林对待分类样本进行分类或预测，分类的原则是投票法，预测的原则是简单平均。

随机森林模型评价因素

1）每棵树生长越茂盛，组成森林的分类性能越好；

2）每棵树之间的相关性越差，或树之间是独立的，则森林的分类性能越好。

减小特征选择个数m，树的相关性和分类能力也会相应的降低；增大m，两者也会随之增大。所以关键问题是如何选择最优的m（或者是范围），这也是随机森林唯一的一个参数。 

　　对于分类问题（将某个样本划分到某一类），也就是离散变量问题，CART使用Gini值作为评判标准。定义为Gini=1-∑(P(i)*P(i)),P(i)为当前节点上数据集中第i类样本的比例。例如：分为2类，当前节点上有100个样本，属于第一类的样本有70个，属于第二类的样本有30个，则Gini=1-0.7×07-0.3×03=0.42，可以看出，类别分布越平均，Gini值越大，类分布越不均匀，Gini值越小。

在寻找最佳的分类特征和阈值时，评判标准为：argmax（Gini-GiniLeft-GiniRight），即寻找最佳的特征f和阈值th，使得当前节点的Gini值减去左子节点的Gini和右子节点的Gini值最大。
    随机森林特点（R语言） 
   
    library(randomForest)
    set.seed(100)
    ntree_fit<-randomForest(SMOTE_formula,data=train_split_dataset,ntree=1000,importance=TRUE,na.action=na.exclude)
    SMOTE_formula为随机森林的特征选择y~x1+x2+x3....
    SMOTE_formula <- is_signed ~  u_brand_name +  u_media_first_name  + ...
    data为数据集
    ntree为建立随机森林的个数，默认个数为500（没有深度选择）
    na.action=na.exclude缺失数据时，处理方式
    importance逻辑参数，是否计算各个变量在模型中的重要性
    预测时的用法：
    类别预测
    new_comer_predict_test_prob<-predict(ntree_fit,newdata=test_split_dataset,type="class")
    可能概率预测
    new_comer_predict_test_prob<-predict(ntree_fit,newdata=src_data,type="response")
    后验估计的准确性？
    从几率（odds）的角度考虑：几率表达的是样本属于正类的可能性与属于负类的可能性的比值。模型对于样本的预测几率为y/1−y。 
模型在做出决策时，当然希望能够遵循真实样本总体的正负类样本分布：设 θ 等于正类样本数除以全部样本数，那么样本的真实几率为 θ/1−θ 。当观测 
几率大于真实几率时，也就是 y^>θ 时，那么就判定这个样本属于正类。
虽然我们无法获悉真实样本总体，但之于训练集，存在这样一个假设：训练集是真实样本总体的无偏采样。正是因为这个假设，所以认为训练集的观测几率 θ/1−θ 就代表了真实几率 θ/1−θ 。