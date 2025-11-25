# Steps to apply Kafka yaml Files 

1. Apply kafka-namespace.yaml 
2. Execute the following command to bring up strimzi-operator deployment kubectl create -n kafka -f 'https://strimzi.io/install/latest?namespace=kafka'
3. Apply kafka.yaml
4. Apply kafka-controllers.yaml
5. Apply kafka-broker-pools.yaml
