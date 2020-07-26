# Model List:
***
* User
* Blog
* Category
* Tag

***
### Users Table
|    column            |    type       |    max length    |    default    |      constraints    |
|----------------------|---------------|------------------|---------------|:-------------------:|
|    username          |    varchar    |        50        |       no      |    not null, unique |
|    name              |    varchar    |        50        |       no      |    not null         |
|    email             |    varchar    |                  |       no      |    not null, unique |
|    profile           |    bytea      |                  |       no      |                     |
|    hashedPassword    |    bytea      |                  |       no      |                     |
|    role              |    integer    |                  |       yes     |                     |
|    photo             |    buffer     |     1000000      |       no      |    not null         |


### Blogs Table
|    column           |    type       |    max length    |    default    |                constraints              |
|---------------------|---------------|------------------|---------------|:---------------------------------------:|
|    title            |    string     |      160         |       no      | not null, unique                        |
|    slug             |    string     |                  |       no      | not null, unique                        |
|    body             |    string     |   2000000        |       no      | not null                                |
|    excerpt          |    string     |     100          |       no      |                                         |
|    mtitle           |    string     |                  |       no      |                                         |
|    mdesc            |    string     |                  |       no      |                                         |
|    photo            |    buffer     |  1000000         |       no      | not null                                |
|    categoryId       |    integer    |                  |       no      | not null, references: (categories.id)   |
|    tag Id           |    integer    |                  |       no      | not null, references: (tags.id)         |
|    postedBy         |    integer    |                  |       no      | not null, references: (users.id)        |

### Categories Table
| column    | type    | max length | default | constraints                           |
|-----------|---------|------------|---------|---------------------------------------|
| name      | string  |      50    | no      | not null, unique                      |
| slug      | string  |            | no      | not null, unique                      |


### Tags Table
| column    | type    | max length | default | constraints                           |
|-----------|---------|------------|---------|---------------------------------------|
| name      | string  |      50    | no      | not null, unique                      |
| slug      | string  |            | no      | not null, unique                      |
