# Hibernate HQL Skill 3 - Sorting, Pagination & Aggregates

## Overview
This project demonstrates advanced HQL operations including:
- Sorting (ASC/DESC)
- Pagination
- Aggregate functions (COUNT, MIN, MAX, AVG, SUM)
- GROUP BY operations
- Filtering with WHERE
- Pattern matching with LIKE

## Technologies
- Java 8+
- Hibernate 5.x
- MySQL/PostgreSQL
- Maven

## Setup
1. Clone the repository
2. Update database credentials in `src/main/resources/hibernate.cfg.xml`
   - Set correct JDBC URL, username, password
   - Example for MySQL: jdbc:mysql://localhost:3306/hql_lab?useSSL=false&amp;serverTimezone=UTC
3. `mvn clean compile`
4. Run `ProductDataLoader.main()` once to populate sample data (or uncomment in HQLDemo)
5. Execute `mvn exec:java -Dexec.mainClass="com.fsad.skill3.HQLDemo"`

## Tasks Completed
- Product entity setup
- Sample data insertion (8 products)
- Sorting by price and quantity
- Pagination implementation
- Aggregate operations
- GROUP BY queries
- Price range filtering
- LIKE pattern matching

## Author
[Your Name]

## Testing
All queries produce expected outputs matching the lab guide.
