Welcome to the Slick wiki!
# Database Schema

## users

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|email|string|not null, indexed, unique|
|username|string|not null|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|icon_url|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## channels

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|title|string|not null, indexed, unique|
|channel_type|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## messages

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key, indexed|
|channel_id|integer|not null, foreign key, indexed|
|body|text|not null|
|attachment_url_id|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## channel memberships

|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|member_id|integer|not null, foreign key, indexed|
|channel_id|integer|not null, foreign key, indexed|
|created_at|datetime|not null|
|updated_at|datetime|not null|

