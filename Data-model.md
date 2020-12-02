# NoSQL
## Графическое представление
![](https://raw.githubusercontent.com/moevm/nosql2h20-birds-neo4j/c5ca6de2c8a780d80ae04d03c107e41e9fdf2837/usecase/images/arrows.svg)
## Nodes
1. Bird 

    * bird_id - идентификатор птицы. Type: Integer. Size: 4b.
2. File

    * URL - ссылка на файл с фотографией. Type: String. Size: 100*2b = 200b.
3. Kind

    * name - название вида птицы. Type: String. Size: 50*2b = 100b.
4. Place

    * latitude - широта координаты. Type: Integer. Size: 4b.
    * longtitude - долгота координаты. Type: Integer. Size: 4b.

Total size: 312b
## Relationships
1. Contains - Bird -> File
2. Is - Bird -> Kind
3. Found at - Bird -> Place
## Избыточность модели
Пусть: количество птиц - N.

1. Чистый объем: N * 312b.

2. Фактический объем: N * 3 * 34b * 312b = N * 31824b.

Избыточность: (N * 31824b)/(N * 312b).
## Запросы
1. Выбор всех видов птиц
    
    MATCH (p:Kind) 	
    
    RETURN p
2. Выбор птиц по виду

    MATCH (id:Bird)-[:Is]->(Kind {name: "Грач"})
    
    RETURN id
3. Выбор конкретных птиц

    MATCH (a:Bird {Bird_id: 1}) 
    
    RETURN a
4. Выбор всех птиц

    MATCH (a:Bird) 
    
    RETURN a
5. Просмотр ареала птиц конкретного вида

    MATCH (a:Bird)-[:Found_at]->(b:Place) 
    
    RETURN b


# SQL
## Графическое представление
![](https://raw.githubusercontent.com/moevm/nosql2h20-birds-neo4j/c5ca6de2c8a780d80ae04d03c107e41e9fdf2837/usecase/images/Untitled%20Diagram.svg)
## Nodes
1. Species

    * name - название вида птицы. Type: String. Size: 50*2b = 100b.
2. Bird

    * bird_id - идентификатор птицы. Type: Integer. Size: 4b.
    * Species - название вида птицы. Type: String. Size: 50*2b = 100b.
    * File - файл с фотографией. Type: String. Size: 100*2b = 200b.
    * Place_id - идентификатор места на карте. Type: Integer. Size: 4b.
3. Places

    * latitude - широта координаты. Type: Integer. Size: 4b.
    * longtitude longtitude - долгота координаты. Type: Integer. Size: 4b.
    * place_id - идентификатор места на карте. Type: Integer. Size: 4b.

Total size: 408b
## Избыточность модели
Пусть: количество птиц - N.

1. Чистый объем: N * 408b.

2. Фактический объем: N * 420b.

Избыточность: (N * 420b)/(N * 408b).

## Запросы
1. Выбор всех видов птиц
    
    SELECT Spec
    
    FROM Species;
2. Выбор птиц по виду

    SELECT Bird.Bird_id
    
    FROM Bird
    WHERE (((Bird.[Species])="Грач"));
3. Выбор конкретных птиц

    SELECT *
    
    FROM Bird
    WHERE Bird_id=1;
4. Выбор всех птиц

    SELECT *
    
    FROM Bird;
5. Просмотр ареала птиц конкретного вида

    SELECT latitude, longitude
    
    FROM (Species INNER JOIN Bird ON Bird.Species=Species.Spec) 
    
    INNER JOIN Places ON Places.Place_id=Bird.place_id;

# MongoDB (доп. задание)
## Графическое представление
![](https://raw.githubusercontent.com/moevm/nosql2h20-birds-neo4j/4bc6a2ced31f3d425aa22b3213829295e2a090e5/usecase/images/Untitled%20Diagram%20(2).svg)
## Nodes
Bird

* id - идентификатор. Type: ObjectId. Size: 12b.
* File - файл с фотографией. Type: String. Size: 100*2b = 200b.
* type - название вида птицы. Type: String. Size: 50*2b = 100b.
* place

    * latitude - широта координаты. Type: Integer. Size: 4b.
    * longtitude - долгота координаты. Type: Integer. Size: 4b.


Total size: 320b
## Избыточность модели
Пусть: количество птиц - N.

1. Чистый объем: N * 320b.

2. Фактический объем: N * 320b.

Избыточность отсутствует.
## Запросы
1. Выбор всех видов птиц

    db.collection.distinct("type")
2. Выбор птиц по виду

    db.collection.find({type: "Грач"})
3. Выбор конкретных птиц

    db.collection.find({id: "1"})
4. Выбор всех птиц
    
    db.collection.find({ })
5. Просмотр ареала птиц конкретного вида

    db.collection.find({place: {type: "Сорока"}})

## Сравнение NoSQL и SQL
При расчете объема данных избыточность модели Neo4j получилась много выше, чем избыточность SQL, у MongoDB избыточность отсутствует. При этом запросы Neo4j и MongoDB компактнее и их выполнение занимает меньше времени. Из всего вышесказанного можно сделать вывод, что MongoDB для данной задачи подходит больше.