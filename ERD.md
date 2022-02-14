# 1차 설계물
![File](https://user-images.githubusercontent.com/48946398/141831058-1e068e7b-c37d-4a58-9c31-acfcf0684444.jpg)
# 2차 설계물
<img width="974" alt="스크린샷 2022-02-14 오후 5 12 31" src="https://user-images.githubusercontent.com/48946398/153825152-53f6e7a1-1179-43b8-90cf-4f4b5329afdb.png">
````

CREATE TABLE `ad_owner` (
	`id`	int	NOT NULL	DEFAULT auto increment,
	`nickname`	VARCHAR(10)	NULL
);

CREATE TABLE `ad` (
	`id`	int	NOT NULL,
	`owner_id`	int	NOT NULL	DEFAULT auto increment,
	`title`	VARCHAR(100)	NULL,
	`content`	VARCHAR(100)	NULL,
	`url_id`	int	NOT NULL,
	`id2`	int	NOT NULL
);

CREATE TABLE `ad_url` (
	`id`	int	NOT NULL,
	`url`	VARCHAR(100)	NULL
);

CREATE TABLE `ad_img` (
	`location`	VARCHAR(100)	NULL,
	`id`	int	NOT NULL,
	`owner_id`	int	NOT NULL	DEFAULT auto increment
);

ALTER TABLE `ad_owner` ADD CONSTRAINT `PK_AD_OWNER` PRIMARY KEY (
	`id`
);

ALTER TABLE `ad` ADD CONSTRAINT `PK_AD` PRIMARY KEY (
	`id`,
	`owner_id`
);

ALTER TABLE `ad_url` ADD CONSTRAINT `PK_AD_URL` PRIMARY KEY (
	`id`
);

ALTER TABLE `ad` ADD CONSTRAINT `FK_ad_owner_TO_ad_1` FOREIGN KEY (
	`owner_id`
)
REFERENCES `ad_owner` (
	`id`
);
`````