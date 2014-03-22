___
###第一部分：基本语法

  1. 用全局命令`use`来切换数据库

        use mydb  //切换到名为mydb的数据库
      
      >注：数据库是否存在不影响。若不存在，会在创建第一个集合时自行生成

  2. 向数据库插入数据（已切换之数据库mydb）

        db.unicorns.insert({name: "mlx", age: "24"});
        //此时即会创建数据库mydb并创建集合things,将数据存入集合things

  3. 查询数据

        //查询所有数据并显示查询结果的头20条（如果结果多于20条，用命令it迭代显示剩余数据）
        db.unicorns.find();
        结果：
        { "_id" : ObjectId("532d36a399592aec20f53dac"), "name" : "mlx", "age" : 24 }

  4. 清除某个集合中所有的数据 （以集合unicorns为例）

        db.unicorns.remove();
        
  5. 数据库删除

        use mydb
        db.dropDatabase();
        输出：
        { "dropped" : "mydb", "ok" : 1 }
        //表明数据库mydb已删除
    
  6. 插入一些备用数据

        db.unicorns.insert({name: 'Horny', dob: new Date(1992,2,13,7,47), loves: ['carrot','papaya'], weight: 600, gender: 'm', vampires: 63});
        db.unicorns.insert({name: 'Aurora', dob: new Date(1991, 0, 24, 13, 0), loves:['carrot', 'grape'], weight: 450, gender: 'f', vampires: 43});
        db.unicorns.insert({name: 'Unicrom', dob: new Date(1973, 1, 9, 22, 10), loves:['energon', 'redbull'], weight: 984, gender: 'm', vampires: 182});
        db.unicorns.insert({name: 'Roooooodles', dob: new Date(1979, 7, 18, 18, 44), loves: ['apple'], weight: 575, gender: 'm', vampires: 99});
        db.unicorns.insert({name: 'Solnara', dob: new Date(1985, 6, 4, 2, 1), loves:['apple', 'carrot', 'chocolate'], weight:550, gender:'f', vampires:80});
        db.unicorns.insert({name:'Ayna', dob: new Date(1998, 2, 7, 8, 30), loves: ['strawberry', 'lemon'], weight: 733, gender: 'f', vampires: 40});
        db.unicorns.insert({name:'Kenny', dob: new Date(1997, 6, 1, 10, 42), loves: ['grape', 'lemon'], weight: 690, gender: 'm', vampires: 39});
        db.unicorns.insert({name: 'Raleigh', dob: new Date(2005, 4, 3, 0, 57), loves:['apple', 'sugar'], weight: 421, gender: 'm', vampires: 2});
        db.unicorns.insert({name: 'Leia', dob: new Date(2001, 9, 8, 14, 53), loves: ['apple', 'watermelon'], weight: 601, gender: 'f', vampires: 33});
        db.unicorns.insert({name: 'Pilot', dob: new Date(1997, 2, 1, 5, 3), loves: ['apple', 'watermelon'], weight: 650, gender: 'm', vampires: 54});
        db.unicorns.insert({name: 'Nimue', dob: new Date(1999, 11, 20, 16, 15), loves:['grape', 'carrot'], weight: 540, gender: 'f'});
        db.unicorns.insert({name: 'Dunx', dob: new Date(1976, 6, 18, 18, 18), loves: ['grape', 'watermelon'], weight: 704, gender: 'm', vampires: 165});
        
  7. 条件查询（选择器）

    > {field: value}用以查找所有field等于value的文档。
    通过{field1: value1, field2: value2}的形式可以实现与操作
    `$lt`、`$lte`、`$gt`、`$gte`以及`$ne`分别表示小于、小于等于、大于、大于等于以及不等于
    
        例：查找所有体重超过700磅的雄性独角兽（unicorn）
        
        db.unicorns.find({gender:'m', weight: {$gt: 700}});
        
    > `$exists用以匹配某一个字段是否存在`
    
        例：查找不存在字段vampires的文档
        
        db.unicorns.find({vampires: {$exists: false}});
    
    > `$or`或操作 返回满足其中或条件的结果集
    
        例： 查找或者喜欢苹果的雌性独角兽,或者喜欢橘子的雌性独角兽,或者体重小于500的雌性独角兽
        
        db.unicorns.find({gender: 'f', $or: [{loves: 'apple'},{loves: 'orange'},{weight: {$lt: 500}}]});
        
    > loves字段是一个数组。在MongoDB中数组是一级对象(first class object)。这是非常非常有用的功能。更有意思的是基于数组的选择是非常简单的: {loves: 'watermelon'}就会找到 loves 中含有 watermelon 这个值的所有文档。
    

    > `count()`,`remove()`和`find()`用法类似
    
  8. 更新update()