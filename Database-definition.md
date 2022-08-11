## The concepts
The database development is based on _Database Normalization Rules_ and some conventional rules:
- The **entities** names are **plural**.
- The **columns** names are in **singular**.
- The **pivot** table **name** is in **singular** using the others two entities names **splited by underline**.
- The **foreign coluns** are origin table name in **singular** with **"_id"** sufix.
- All **entities** has a PK in the **first column** named **id**.

## Main Entities
- Pizza
- Order
- Client

## MER diagram

![diagrama MER](https://media.discordapp.net/attachments/659784900039278621/1007047404303962224/EER.png?width=811&height=661)

_Developer by: Luis Eduardo_

## Default DUMP
```sql
-- MySQL dump 10.13  Distrib 8.0.30, for Win64 (x86_64)
--
-- Host: 127.0.0.1    Database: vitor_pizzas
-- ------------------------------------------------------
-- Server version	8.0.30

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!50503 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Table structure for table `adresses`
--

DROP TABLE IF EXISTS `adresses`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `adresses` (
  `id` int NOT NULL AUTO_INCREMENT,
  `street_adress` varchar(255) NOT NULL,
  `city` varchar(255) NOT NULL,
  `state_province` varchar(255) NOT NULL,
  `clients_id` int NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_adresses_clients1_idx` (`clients_id`),
  CONSTRAINT `fk_adresses_clients1` FOREIGN KEY (`clients_id`) REFERENCES `clients` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `adresses`
--

LOCK TABLES `adresses` WRITE;
/*!40000 ALTER TABLE `adresses` DISABLE KEYS */;
INSERT INTO `adresses` VALUES (1,'mariano torres 21','curitiba','pr',1),(2,'av sete de setembro 1900','curitiba','pr',1),(3,'av batel 2000','curitiba','pr',2);
/*!40000 ALTER TABLE `adresses` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `categorie_pizza`
--

DROP TABLE IF EXISTS `categorie_pizza`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `categorie_pizza` (
  `pizza_id` int NOT NULL,
  `categorie_id` int NOT NULL,
  PRIMARY KEY (`pizza_id`,`categorie_id`),
  KEY `fk_pizzas_has_categories_categories1_idx` (`categorie_id`),
  KEY `fk_pizzas_has_categories_pizzas1_idx` (`pizza_id`),
  CONSTRAINT `fk_pizzas_has_categories_categories1` FOREIGN KEY (`categorie_id`) REFERENCES `categories` (`id`),
  CONSTRAINT `fk_pizzas_has_categories_pizzas1` FOREIGN KEY (`pizza_id`) REFERENCES `menu` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `categorie_pizza`
--

LOCK TABLES `categorie_pizza` WRITE;
/*!40000 ALTER TABLE `categorie_pizza` DISABLE KEYS */;
INSERT INTO `categorie_pizza` VALUES (4,1),(1,2),(2,2),(3,2),(5,3),(6,3),(7,3),(4,4),(7,4);
/*!40000 ALTER TABLE `categorie_pizza` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `categories`
--

DROP TABLE IF EXISTS `categories`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `categories` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `categories`
--

LOCK TABLES `categories` WRITE;
/*!40000 ALTER TABLE `categories` DISABLE KEYS */;
INSERT INTO `categories` VALUES (1,'vegetarian'),(2,'traditional'),(3,'sweet pizzas'),(4,'promotion');
/*!40000 ALTER TABLE `categories` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `clients`
--

DROP TABLE IF EXISTS `clients`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `clients` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `phone` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `birth_date` varchar(255) DEFAULT NULL,
  `marital_status` varchar(255) DEFAULT NULL,
  `adress_id` int NOT NULL,
  `gender` varchar(255) DEFAULT NULL,
  `password` varchar(255) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_clients_adresses1_idx` (`adress_id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `clients`
--

LOCK TABLES `clients` WRITE;
/*!40000 ALTER TABLE `clients` DISABLE KEYS */;
INSERT INTO `clients` VALUES (1,'rodrigo','41996484323','rodrigo@gmail.com','21/10/1990','married',1,'male','123456'),(2,'ana','41996484343','ana@gmail.com','21/10/1991','single',3,'female','123456');
/*!40000 ALTER TABLE `clients` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `ingredient_order_item`
--

DROP TABLE IF EXISTS `ingredient_order_item`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `ingredient_order_item` (
  `order_item_id` int NOT NULL,
  `ingredient_id` int NOT NULL,
  PRIMARY KEY (`order_item_id`,`ingredient_id`),
  KEY `fk_orders_items_has_ingredients_ingredients1_idx` (`ingredient_id`),
  KEY `fk_orders_items_has_ingredients_orders_items1_idx` (`order_item_id`),
  CONSTRAINT `fk_orders_items_has_ingredients_ingredients1` FOREIGN KEY (`ingredient_id`) REFERENCES `ingredients` (`id`),
  CONSTRAINT `fk_orders_items_has_ingredients_orders_items1` FOREIGN KEY (`order_item_id`) REFERENCES `orders_items` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `ingredient_order_item`
--

LOCK TABLES `ingredient_order_item` WRITE;
/*!40000 ALTER TABLE `ingredient_order_item` DISABLE KEYS */;
INSERT INTO `ingredient_order_item` VALUES (1,1),(2,1),(1,2),(2,2),(3,2),(2,3),(2,4),(3,8),(3,9),(4,10),(4,11),(4,12);
/*!40000 ALTER TABLE `ingredient_order_item` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `ingredient_pizza`
--

DROP TABLE IF EXISTS `ingredient_pizza`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `ingredient_pizza` (
  `pizza_id` int NOT NULL,
  `ingredient_id` int NOT NULL,
  PRIMARY KEY (`pizza_id`,`ingredient_id`),
  KEY `fk_pizzas_has_ingredients_ingredients1_idx` (`ingredient_id`),
  KEY `fk_pizzas_has_ingredients_pizzas1_idx` (`pizza_id`),
  CONSTRAINT `fk_pizzas_has_ingredients_ingredients1` FOREIGN KEY (`ingredient_id`) REFERENCES `ingredients` (`id`),
  CONSTRAINT `fk_pizzas_has_ingredients_pizzas1` FOREIGN KEY (`pizza_id`) REFERENCES `menu` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `ingredient_pizza`
--

LOCK TABLES `ingredient_pizza` WRITE;
/*!40000 ALTER TABLE `ingredient_pizza` DISABLE KEYS */;
INSERT INTO `ingredient_pizza` VALUES (1,1),(2,1),(3,1),(4,1),(6,1),(1,2),(2,2),(3,2),(4,2),(5,2),(4,4),(4,5),(1,6),(2,7),(5,8),(5,9),(6,9),(6,10),(7,10),(7,11),(7,12);
/*!40000 ALTER TABLE `ingredient_pizza` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `ingredients`
--

DROP TABLE IF EXISTS `ingredients`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `ingredients` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=13 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `ingredients`
--

LOCK TABLES `ingredients` WRITE;
/*!40000 ALTER TABLE `ingredients` DISABLE KEYS */;
INSERT INTO `ingredients` VALUES (1,'tomato sauce'),(2,'mozzarela chesse'),(3,'fresh tomatoes'),(4,'basil'),(5,'azapa olives'),(6,'garlic crips'),(7,'anchovy'),(8,'white chocolate'),(9,'strawberry'),(10,'dark chocolate'),(11,'sugar'),(12,'cinamon');
/*!40000 ALTER TABLE `ingredients` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `menu`
--

DROP TABLE IF EXISTS `menu`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `menu` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  `is_active` tinyint(1) DEFAULT '1',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=8 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `menu`
--

LOCK TABLES `menu` WRITE;
/*!40000 ALTER TABLE `menu` DISABLE KEYS */;
INSERT INTO `menu` VALUES (1,'garlic',1),(2,'aliche',1),(3,'mozzarella',1),(4,'marguerita',1),(5,'dark chocolate',1),(6,'white chocolate',1),(7,'banana',1);
/*!40000 ALTER TABLE `menu` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `menu_size`
--

DROP TABLE IF EXISTS `menu_size`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `menu_size` (
  `menu_id` int NOT NULL,
  `size_id` int NOT NULL,
  `price` float NOT NULL,
  PRIMARY KEY (`menu_id`,`size_id`),
  KEY `fk_pizzas_has_sizes_sizes1_idx` (`size_id`),
  KEY `fk_pizzas_has_sizes_pizzas1_idx` (`menu_id`),
  CONSTRAINT `fk_pizzas_has_sizes_pizzas1` FOREIGN KEY (`menu_id`) REFERENCES `menu` (`id`),
  CONSTRAINT `fk_pizzas_has_sizes_sizes1` FOREIGN KEY (`size_id`) REFERENCES `sizes` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `menu_size`
--

LOCK TABLES `menu_size` WRITE;
/*!40000 ALTER TABLE `menu_size` DISABLE KEYS */;
INSERT INTO `menu_size` VALUES (1,1,10),(1,2,20),(1,3,30),(2,1,10),(2,2,20),(2,3,30),(3,1,10),(3,2,20),(3,3,30),(4,1,10),(4,2,20),(4,3,30),(5,1,10),(5,2,20),(6,1,10),(6,2,20),(7,1,10);
/*!40000 ALTER TABLE `menu_size` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `orders`
--

DROP TABLE IF EXISTS `orders`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `orders` (
  `id` int NOT NULL AUTO_INCREMENT,
  `status` varchar(45) NOT NULL,
  `client_id` int NOT NULL,
  `payment_method` varchar(45) NOT NULL,
  `price` float NOT NULL,
  `adress_id` int NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_orders_clients1_idx` (`client_id`),
  KEY `fk_orders_adresses1_idx` (`adress_id`),
  CONSTRAINT `fk_orders_adresses1` FOREIGN KEY (`adress_id`) REFERENCES `adresses` (`id`),
  CONSTRAINT `fk_orders_clients1` FOREIGN KEY (`client_id`) REFERENCES `clients` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=3 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `orders`
--

LOCK TABLES `orders` WRITE;
/*!40000 ALTER TABLE `orders` DISABLE KEYS */;
INSERT INTO `orders` VALUES (1,'pronto',1,'money',60,2),(2,'recebido',2,'credit card',30,3);
/*!40000 ALTER TABLE `orders` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `orders_items`
--

DROP TABLE IF EXISTS `orders_items`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `orders_items` (
  `id` int NOT NULL AUTO_INCREMENT,
  `order_id` int NOT NULL,
  `pizza_id` int NOT NULL,
  `sizes_id` int NOT NULL,
  `quantity` int NOT NULL,
  `price` float NOT NULL,
  PRIMARY KEY (`id`),
  KEY `fk_orders_has_pizzas_pizzas1_idx` (`pizza_id`),
  KEY `fk_orders_has_pizzas_orders1_idx` (`order_id`),
  KEY `fk__sizes1_idx` (`sizes_id`),
  CONSTRAINT `fk__sizes1` FOREIGN KEY (`sizes_id`) REFERENCES `sizes` (`id`),
  CONSTRAINT `fk_orders_has_pizzas_orders1` FOREIGN KEY (`order_id`) REFERENCES `orders` (`id`),
  CONSTRAINT `fk_orders_has_pizzas_pizzas1` FOREIGN KEY (`pizza_id`) REFERENCES `menu` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `orders_items`
--

LOCK TABLES `orders_items` WRITE;
/*!40000 ALTER TABLE `orders_items` DISABLE KEYS */;
INSERT INTO `orders_items` VALUES (1,1,3,3,1,30),(2,1,4,3,1,30),(3,2,7,1,1,10),(4,2,5,2,1,20);
/*!40000 ALTER TABLE `orders_items` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Table structure for table `sizes`
--

DROP TABLE IF EXISTS `sizes`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!50503 SET character_set_client = utf8mb4 */;
CREATE TABLE `sizes` (
  `id` int NOT NULL AUTO_INCREMENT,
  `size` varchar(45) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=4 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Dumping data for table `sizes`
--

LOCK TABLES `sizes` WRITE;
/*!40000 ALTER TABLE `sizes` DISABLE KEYS */;
INSERT INTO `sizes` VALUES (1,'small'),(2,'medium'),(3,'large');
/*!40000 ALTER TABLE `sizes` ENABLE KEYS */;
UNLOCK TABLES;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2022-08-10 19:15:06
```