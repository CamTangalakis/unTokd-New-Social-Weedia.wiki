# Untokd

## Users
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| Username      | string        |
| Email         | string        |
| HashedPassword| binary string |
| createdAt     | date          |
| updatedAt     | date          |

## Strains
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| storeId       | int           |
| name          | string        |
| strain        | string        |
| description   | string        |
| createdAt     | date          |
| updatedAt     | date          |

## Store
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| ownerId       | int           |
| name          | string        |
| createdAt     | date          |
| updatedAt     | date          |

## Checkin
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| strainId      | int           |
| comment       | string        |
| createdAt     | date          |
| updatedAt     | date          |

# Favorites
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| strainId      | int           |
