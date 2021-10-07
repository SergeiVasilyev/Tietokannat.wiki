# Rikostapahtuma

[https://mystery.knightlab.com](https://mystery.knightlab.com)

A crime has taken place and the detective needs your help. The detective gave you the crime scene report, but you somehow lost it. You vaguely remember that the crime was a ​**murder**​ that occurred sometime on ​**Jan.15, 2018**​ and that it took place in **​SQL City**​. Start by retrieving the corresponding crime scene report from the police department’s database.

![schema](https://github.com/SergeiVasilyev/Tietokannat/blob/main/docs/pics/schema.png)

```sql
SELECT *
FROM crime_scene_report
WHERE city = 'SQL City' AND type = 'murder' AND date = 20180115;
```

> Security footage shows that there were 2 witnesses. The first witness lives at the last house on "Northwestern Dr". The second witness, named Annabel, lives somewhere on "Franklin Ave".

### 1. Silminnäkijä 1
```sql
SELECT max(address_number)
FROM person
WHERE address_street_name LIKE 'Northwestern%'
```

> Northwestern Dr 4919

ID | Name | License ID | Address number | Address street name | ssn
---|---|---|---|---|---
14887 |	Morty Schapiro | 118009 | 4919 | Northwestern Dr | 111564949


### 2. Silminnäkijä 2
```sql       
SELECT *
FROM person
WHERE address_street_name Like 'Franklin Ave' AND name LIKE 'Annabel%'
```
ID | Name | License ID | Address number | Address street name | ssn
---|---|---|---|---|---
16371 | Annabel Miller | 490173 | 103 | Franklin Ave | 318771143


### 3. Kysely kuulusteluun
```sql
SELECT *
FROM interview
WHERE person_id = 16371 OR person_id = 14887
```
> **Morty Schapiro:**
> I heard a gunshot and then saw a **man** run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with **"48Z"**. Only **gold **members have those bags. The man got into a car with a plate that included **"H42W"**.

> **Annabel Miller:**
> I saw the murder happen, and I recognized the killer from my gym when I was working out last week on **January the 9th**.


### 4. Saadaan 2 henkilöä


```sql
SELECT *
FROM get_fit_now_member
WHERE id LIKE '48Z%' AND membership_status = 'gold' AND check_in_date = 20180109
```

id |	person_id |	name |	membership_start_date |	membership_status
---|---|---|---|---
48Z7A |	28819 |	Joe Germuska |	20160305 |	gold
48Z55 |	67318 |	Jeremy Bowers|	20160101 |	gold

### 5. Saadaan person ID ja drivers_license ID

```sql
SELECT drivers_license.id AS license, person.id, name
FROM drivers_license INNER JOIN person ON license_id = drivers_license.id
WHERE plate_number LIKE '%H42W%' AND gender = 'male'
```

license | id | name
---|---|---
664760 | 51739 | Tushar Chandra
423327 | 67318 | Jeremy Bowers

### 6. Saadaan murhaajan nimi
```sql
SELECT drivers_license.id AS license, person.id, name
FROM drivers_license INNER JOIN person ON license_id = drivers_license.id
WHERE plate_number LIKE '%H42W%' AND gender = 'male' AND person.id IN (28819, 67318)
```

license | id | name
---|---|---
423327 | 67318 | Jeremy Bowers


> Vastaus on **Jeremy Bowers**

    
________________

# Murhan tilaajan selvittaminen
Hetaan Jeremy Bowers kuulustelupöytäkirja

```sql
SELECT *
FROM interview
WHERE person_id = 67318
```
> I was hired by a **woman** with a lot of money. I don't know her name but I know she's around **5'5" (65") or 5'7" (67")**. She has **red hair** and she drives a **Tesla Model S**. I know that she attended the **SQL Symphony Concert 3 times in December 2017**.


```sql
SELECT *
FROM drivers_license
WHERE gender = 'female'
   AND car_model = 'Model S'
   AND car_make = 'Tesla'
   AND hair_color = 'red'
   AND height BETWEEN 65 AND 67
```

id|	age|	height|	eye_color|	hair_color|	gender|	plate_number|	car_make|	car_model
---|---|---|---|---|---|---|---|---
202298|	68|	66|	green|	red|	female|	500123|	Tesla|	Model S
291182|	65|	66|	blue|	red|	female|	08CM64|	Tesla|	Model S
918773|	48|	65|	black|	red|	female|	917UU3|	Tesla|	Model S


```sql
SELECT person.id, person.name, event_name, COUNT(person_id) 
FROM drivers_license
	INNER JOIN person ON license_id = drivers_license.id
	INNER JOIN facebook_event_checkin ON person.id = facebook_event_checkin.person_id
WHERE gender = 'female'
   AND car_model = 'Model S'
   AND car_make = 'Tesla'
   AND hair_color = 'red'
   AND height BETWEEN 65 AND 67
   AND event_name = 'SQL Symphony Concert'
   AND date BETWEEN 20171201 AND 20171231
   
```
id|	name|	event_name|	COUNT(person_id)
---|---|---|---
99716|	Miranda Priestly|	SQL Symphony Concert|	3


### Ratkaisu INTERSECTin kautta

```sql
SELECT person_id
FROM facebook_event_checkin
WHERE event_name = 'SQL Symphony Concert'
   AND date BETWEEN 20171201 AND 20171231             
GROUP BY person_id
HAVING COUNT(person_id) = 3

INTERSECT

SELECT person.id
FROM drivers_license 
INNER JOIN person ON drivers_license.id = person.license_id
WHERE gender = 'female' 
   AND hair_color = 'red' 
   AND car_make = 'Tesla' 
   AND car_model = 'Model S'
   AND height BETWEEN 65 AND 67
```


__________________________

### Kysely 4-6 yhdessä

```sql
SELECT drivers_license.id AS license, person.id, person.name
FROM drivers_license 
   INNER JOIN person ON license_id = drivers_license.id
   INNER JOIN get_fit_now_member ON person.id = person_id
   INNER JOIN get_fit_now_check_in ON get_fit_now_member.id = membership_id
WHERE gender = 'male'
   AND plate_number LIKE '%H42W%'
   AND membership_id LIKE '48Z%'
   AND check_in_date = 20180109
```

toimii myös tämä koodi

```sql
SELECT drivers_license.id AS license, person.id, person.name
FROM drivers_license 
   INNER JOIN person ON license_id = drivers_license.id
   INNER JOIN get_fit_now_member ON person.id = person_id
   INNER JOIN get_fit_now_check_in ON get_fit_now_member.id = membership_id
WHERE plate_number LIKE '%H42W%'
```

              