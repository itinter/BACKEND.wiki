create table Url(
	id int AUTO_INCREMENT primary key,
	url varchar(255) not null unique,
	date datetime DEFAULT CURRENT_TIMESTAMP
);
create table Xpath(
	id_url int,
	xpath char(255),
	uidisplay nvarchar(255),
	elementid varchar(50),
	elementname varchar(50),
	FOREIGN KEY (id_url) REFERENCES Url(id),
	primary key(id_url,xpath)
)
