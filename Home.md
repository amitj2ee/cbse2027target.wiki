Welcome to the cbse2027target wiki!
Data model
USER
-----
id
name
email
password_hash
role
created_at


SUBJECT
-------
id
name


USER_SUBJECT
------------
user_id
subject_id


EXAM
----
id
name
description
official_url


EXAM_EVENT
----------
id
exam_id
event_type
start_date
end_date
source_url
status


UPDATE
------
id
title
summary
content
source_name
source_url
source_type
published_at
verified


PAPER
-----
id
subject_id
year
paper_type
title
file_url
source_url
verified