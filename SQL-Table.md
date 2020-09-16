```
CREATE TABLE account(  
    accountId int NOT NULL AUTO_INCREMENT,  
    /*MD5*/passwordHash char(32)NOT NULL,  
    displayName varchar(30) NOT NULL,  
    email varchar(30) NOT NULL,  
    birthday Date,  
    PRIMARY KEY(accountId)  
);  

CREATE TABLE exhibition(  
    exhibitionId int NOT NULL AUTO_INCREMENT,  
    displayName varchar(30)NOT NULL,  
    startDate date NOT NULL,  
    endDate date NOT NULL,  
    location varchar(150),  
    organizerId int NOT NULL,  
    description varchar(1500),  
    popularity int,  
    URL varchar(150),  
    PRIMARY KEY(exhibitionId),  
    FOREIGN KEY(organizerId) REFERENCES account(accountId)  
);  
  
CREATE TABLE booth(  
    boothId int NOT NULL AUTO_INCREMENT,    
    boothPosition varchar(30) NOT NULL,  
    holderId int NOT NULL,  
    exhibitionId int NOT NULL,  
    displayName varchar(30) NOT NULL,  
    popularity int,  
    PRIMARY KEY(boothId),  
    FOREIGN KEY(holderId) REFERENCES account(accountId),  
    FOREIGN KEY(exhibitionId) REFERENCES exhibition(exhibitionId)  
);  
  
CREATE TABLE boothtag(      
    boothTagName varchar(30) NOT NULL,  
    boothId int NOT NULL,  
    PRIMARY KEY(boothTagName, boothId)  
);  
  
CREATE TABLE producttag(  
    productTagName varchar(30) NOT NULL,  
    productId int NOT NULL,  
    PRIMARY KEY(productTagName, productId)  
);  
  
CREATE TABLE announcement(  
    announcementId int NOT NULL AUTO_INCREMENT,  
    accountId int NOT NULL,  
    time DATETIME NOT NULL DEFAULT NOW(),  
    content varchar(300) NOT NULL,  
    PRIMARY KEY(announcementId),  
    FOREIGN KEY(accountId) REFERENCES account(accountId)  
);  
  
CREATE TABLE subscribe(  
    subscribeAccountId int NOT NULL,  
    subscribedAccountId int NOT NULL,  
    subscribeTime  timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,  
    PRIMARY KEY(subscribeAccountId, subscribedAccountId),  
    FOREIGN KEY(subscribeAccountId) REFERENCES Account(accountId)  
);  
  
CREATE TABLE product(  
    productId int NOT NULL AUTO_INCREMENT,  
    holderId int NOT NULL,  
    productName varchar(30) NOT NULL,  
    description varchar(100) NOT NULL,  
    price int NOT NULL,  
    PRIMARY KEY(productId),  
    FOREIGN KEY(holderId) REFERENCES account(accountId)  
);  
  
CREATE TABLE eesorder(  
    orderId int NOT NULL AUTO_INCREMENT,  
    userId int NOT NULL,  
    productId int NOT NULL,  
    amount int NOT NULL,  
    price int NOT NULL,  
    orderTime timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,  
    PRIMARY KEY(orderId),  
    FOREIGN KEY(userId) REFERENCES account(accountId),  
    FOREIGN KEY(productId) REFERENCES product(productId)  
);  
```