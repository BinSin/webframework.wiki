## could not obtain transaction-synchronized Session for current thread

You must enable the transaction support (tx:annotation-driven or @EnableTransactionManagement) and declare the transactionManager and it should work through the SessionFactory.