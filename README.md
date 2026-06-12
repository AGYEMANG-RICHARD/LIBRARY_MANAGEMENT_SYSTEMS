CREATE SCHEMA LIBRARY_MANAGEMENT_SYSTEMS2;
USE LIBRARY_MANAGEMENT_SYSTEMS2;
CREATE TABLE PUBLISHER(Publisher_ID CHAR(10) NOT NULL,
                       Publisher_name VARCHAR(225) NOT NULL,
                       Publisher_adress VARCHAR(14) NOT NULL,
                       CONSTRAINT pk1 PRIMARY KEY(Publisher_ID)
                       );
CREATE TABLE BOOKS(Books_ID INT NOT NULL,
				   Books_title VARCHAR(10) NOT NULL,
                   Books_ISBN VARCHAR(20) NOT NULL,
                   CONSTRAINT pk2 PRIMARY KEY(Books_ID)
                   );

CREATE TABLE MEMBER(Member_ID VARCHAR(10) NOT NULL,
                    Member_name VARCHAR(40) NOT NULL,
                    Member_phone VARCHAR(14) NOT NULL,
                    CONSTRAINT pk3 PRIMARY KEY(Member_ID)
                    );
CREATE TABLE AUTHOR(Author_ID VARCHAR(10) NOT NULL,
                    Author_name VARCHAR(40) NOT NULL,
                    Author_country VARCHAR(10) NOT NULL,
                    CONSTRAINT pk4 PRIMARY KEY(Author_ID)
                    );
CREATE TABLE LOAN(Loan_ID CHAR(10) NOT NULL,
                    Loan_date DATE NOT NULL,
                    Due_date DATE NOT NULL,
                    CONSTRAINT pk5 PRIMARY KEY(Loan_ID)
                    );
                   
                   
