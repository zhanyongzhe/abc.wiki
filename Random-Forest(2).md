关于randomForest算法优化
（1）sklearn用法
（2）spark用法
spark：spark-2.3.0-bin-hadoop2.6 版本
spark mllib库和spark ml库调研
1、spark mllib采用dataframe数据格式，训练model没有问题，在验证model时准确率和召回率不高，通过调参等方式无法达到更好的效果。
怀疑mllib的兼容性不好，通过源数据转为RDD的方式训练model可能会被淘汰，数据df的方式更加灵活+sklearn的用法极为相似。
2、spark ml库
ml库还是采用df的数据格式，在读取、训练没有问题，在model生成时，样例采用Pipline方式，在修正参数不够灵活，Pipline也是sklearn生成
model的重要方式。pipeline = Pipeline(stages=[labelIndexer, featureIndexer, rf, labelConverter])，其中labelIndexer是测试集
标签数据，featureIndexer是特征数据，rf是model数据，labelConverter测试数据。
注：from pyspark.ml.evaluation import MulticlassClassificationEvaluator
evaluator = MulticlassClassificationEvaluator(labelCol="label", predictionCol="prediction",metricName="accuracy")
accuracy = evaluator.evaluate(predictions)





