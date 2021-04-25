# Welcome to the Integrated-Project-3 wiki!


## Chat Server - edit ConnectionUtil.java
`public static String host="167.172.149.212";` - Change IP to your server's IP address

`public static int port=4444;` - Change port to port of your server
 

## Database Design - MySQL

### 'Users' Table
```
create table Users
(
    id        int auto_increment
        primary key,
    username  text null,
    password  text null,
    firstname text null,
    surname   text not null,
    dob       text not null,
    email     text not null,
    uniid     int  null,
    catid     int  null,
    title_id  int  null,
    constraint Users_categories_id_fk
        foreign key (catid) references categories (id)
            on update cascade,
    constraint Users_titles_id_fk
        foreign key (title_id) references titles (id),
    constraint Users_uni_id_fk
        foreign key (uniid) references uni (id)
            on update cascade
);
```


### 'Uni' Table
```
create table uni
(
    id       int  not null
        primary key,
    name     text null,
    location text null
);

```


### 'titles' Table
```
create table titles
(
    id   int  not null,
    name text null,
    constraint titles_id_uindex
        unique (id)
);

alter table titles
    add primary key (id);
```


### 'resources' table

```
create table resources
(
    id         int auto_increment
        primary key,
    file_name  text       null,
    filetobyte mediumblob null
);
```


### 'Replies' table
```
create table Replies
(
    id        int auto_increment
        primary key,
    quest_id  int                                 null,
    text      text                                null,
    user_id   int                                 null,
    timestamp timestamp default CURRENT_TIMESTAMP null,
    constraint quest_id
        foreign key (quest_id) references Questions (id)
            on delete cascade,
    constraint replier
        foreign key (user_id) references Users (id)
            on delete cascade
);
```


### 'Questions' table
```
create table Questions
(
    id        int auto_increment
        primary key,
    text      text                                 null,
    user_id   int                                  null,
    resolved  tinyint(1) default 0                 null,
    timestamp timestamp  default CURRENT_TIMESTAMP null,
    constraint user_id
        foreign key (user_id) references Users (id)
            on update cascade on delete cascade
);
```


### 'profile_pics' table
```
create table profile_pics
(
    id         int auto_increment,
    filetobyte mediumblob null,
    user_id    int        null,
    constraint profile_pics_id_uindex
        unique (id),
    constraint profile_pics_Users_id_fk
        foreign key (user_id) references Users (id)
            on update cascade on delete cascade
);

alter table profile_pics
    add primary key (id);
```


### 'Posts' table
```
create table Posts
(
    id        int auto_increment
        primary key,
    user_id   int                                 null,
    text      text                                null,
    timestamp timestamp default CURRENT_TIMESTAMP null,
    constraint Posts_Users_id_fk
        foreign key (user_id) references Users (id)
            on update cascade on delete cascade
);
```


### 'loginData' table
```
create table loginData
(
    user_id   int                                 not null,
    lastSeenQ timestamp default CURRENT_TIMESTAMP null,
    online    tinyint(1)                          null,
    constraint loginData_user_id_uindex
        unique (user_id),
    constraint loginData_Users_id_fk
        foreign key (user_id) references Users (id)
            on update cascade on delete cascade
);

alter table loginData
    add primary key (user_id)
```


### 'Files' table
```
create table Files
(
    id         int auto_increment
        primary key,
    user_id    int                                 null,
    name       text                                null,
    filetobyte mediumblob                          null,
    timestamp  timestamp default CURRENT_TIMESTAMP null,
    size       text                                null,
    constraint Files_Users_id_fk
        foreign key (user_id) references Users (id)
            on update cascade on delete cascade
);
```


### 'categories' table
```
create table categories
(
    id   int  not null,
    name text null,
    constraint categories_id_uindex
        unique (id)
);

alter table categories
    add primary key (id);
```
