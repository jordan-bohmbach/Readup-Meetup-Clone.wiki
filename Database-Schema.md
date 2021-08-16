![Schema Image Not Found](https://imgur.com/a/05jkYsd)

# users Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| userName | varchar(255) | unique, not null |
| email | varchar(255) | unique, not null |
| hashedPassword | varchar(255) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# venues Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| name | varchar(255) | unique, not null |
| address | varchar(255) | unique, not null |
| city | varchar(255) | not null |
| state | varchar(255) | not null |
| zipCode | varchar(255) | not null |
| lat | decimal | not null |
| lng | decimal | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# userGroups Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| userId | integer | not null, unique, foreign key |
| groupId | integer | not null, unique, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# groups Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| type | varchar(255) | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# rsvps Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| userId | integer | not null, unique, foreign key |
| groupId | integer | not null, unique, foreign key |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

# events Table
| column name | data type | details
| ----------- | ----------- | ----------- |
| id | integer | unique, not null, primary key | 
| hostId | integer | not null, unique, foreign key |
| venueId | integer | not null, unique, foreign key |
| categoryId | integer | not null, unique, foreign key |
| name | varchar(255) | not null |
| date | datetime | not null |
| capacity | integer | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |