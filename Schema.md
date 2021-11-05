# Untokd

## Users
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| username      | string        |
| email         | string        |
| hashedPassword| binary string |
| createdAt     | date          |
| updatedAt     | date          |

Users have many checkins, strains, favoriteStrains, favoriteDispensaries, and comments.
Users can have one dispensary.

## Strains
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| name          | string        |
| strain        | string        |
| description   | string        |
| createdAt     | date          |
| updatedAt     | date          |

Strains have many dispensaries, checkins, and favoriteStrains

## Stock
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| dispensaryId  | int           |
| strainId      | int           |

Each stock item has one strainId and dispensaryId

## Dispensary
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| ownerId       | int           |
| name          | string        |
| createdAt     | date          |
| updatedAt     | date          |

Dispensaries have many strains and favoriteDispensaries, and have one owner (user)

## Checkin
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| strainId      | int           |
| createdAt     | date          |
| updatedAt     | date          |

Checkins have many comments, and one user and strain.

# FavoriteStrains
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| strainId      | int           |

Favorite Strains have one user and strain. 

# FavoriteDispensaries
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| dispensaryId  | int           |

Favorite Dispensaries have one user and dispensary.

# Comments 
| Content       | Type          |
| ------------- | ------------- |
| Id            | int           |
| userId        | int           |
| checkinId     | int           |
| comment       | text          |

Comments have one user and checkin