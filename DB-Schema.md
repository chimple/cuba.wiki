> 1. # Public Schema: Tables & Columns

### [`public.announcement`](https://github.com/chimple/cuba/wiki/DB-Schema#publicannouncement-1)

Stores announcements to be sent to users.

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `title` | `text` | `NULL` |
| `message` | `text` | `NULL` |
| `type` | `text` | `NULL` |
| `image_url` | `text` | `NULL` |
| `custom_icon` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `send_at` | `timestamp with time zone` | `NULL` |
| `target_ids` | `text[]` | `NULL` |



### [`public.assignment`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_by` | `uuid` | `NULL`, `FOREIGN KEY → public.user(id)` |
| `starts_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `ends_at` | `timestamp with time zone` | `NULL` |
| `is_class_wise` | `boolean` | `NOT NULL`, `DEFAULT false` |
| `class_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.class(id)` |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `lesson_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.lesson(id)` |
| `type` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `chapter_id` | `uuid` | `NULL`, `FOREIGN KEY → public.chapter(id)` |
| `course_id` | `uuid` | `NULL`, `FOREIGN KEY → public.course(id)` |
| `source` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `batch_id` | `text` | `NULL` |


### [`public.assignment_cart`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment_cart-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()`, `FOREIGN KEY → public.user(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `lessons` | `text` | `NULL` |
| `updated_at` | `timestamp without time zone` | `DEFAULT now()` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.assignment_user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment_user-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `assignment_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.assignment(id)` |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.auto_chatbot`](https://github.com/chimple/cuba/wiki/DB-Schema#publicauto_chatbot-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `task_data` | `jsonb` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |


### [`public.badge`](https://github.com/chimple/cuba/wiki/DB-Schema#publicbadge-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |


### [`public.chapter`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NULL` |
| `image` | `text` | `NULL` |
| `course_id` | `uuid` | `NULL`, `FOREIGN KEY → public.course(id)` |
| `sort_index` | `integer` | `NULL` |
| `sub_topics` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |


### [`public.chapter_lesson`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter_lesson-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `lesson_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.lesson(id)` |
| `chapter_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.chapter(id)` |
| `sort_index` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |


### [`public.chapter_links`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter_links-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `chapter_id` | `uuid` | `NULL`, `FOREIGN KEY → public.chapter(id)` |
| `link` | `text` | `NULL` |
| `curriculum_id` | `uuid` | `NULL`, `FOREIGN KEY → public.curriculum(id)` |
| `course_id` | `uuid` | `NULL`, `FOREIGN KEY → public.course(id)`, `DEFAULT gen_random_uuid()` |
| `grade_id` | `uuid` | `NULL`, `FOREIGN KEY → public.grade(id)` |
| `updated_at` | `timestamp without time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |

### [`public.chatbot`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchatbot-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `chatbot_doc` | `jsonb` | `NULL` |
| `phonenumber` | `text` | `NOT NULL` |


### [`public.class`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `status` | `text` | `DEFAULT 'active'` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `standard` | `text` | `NULL` |
| `academic_year` | `text` | `NULL` |
| `ops_created_by` | `uuid` | `NULL`, `FOREIGN KEY → public.user(id)` |
| `group_id` | `text` | `NULL` |


### [`public.class_course`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass_course-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `class_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.class(id)` |
| `course_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.course(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `ops_created_by` | `uuid` | `NULL`, `FOREIGN KEY → public.user(id)` |


### [`public.class_invite_code`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass_invite_code-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `code` | `integer` | `NOT NULL` |
| `expires_at` | `timestamp with time zone` | `NOT NULL` |
| `class_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.class(id)` |
| `is_class_code` | `boolean` | `DEFAULT true` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.class_user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass_user-1) 

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `class_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.class(id)` |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `role` | `USER-DEFINED` | `NOT NULL` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `ops_created_by` | `uuid` | `NULL`, `FOREIGN KEY → public.user(id)` |


### [`public.connector_users`](https://github.com/chimple/cuba/wiki/DB-Schema#publicconnector_users-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `email` | `text` | `NOT NULL` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |


### [`public.course`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse-1) 

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `sort_index` | `integer` | `NULL` |
| `subject_id` | `uuid` | `NULL`, `FOREIGN KEY → public.subject(id)` |
| `grade_id` | `uuid` | `NULL`, `FOREIGN KEY → public.grade(id)` |
| `curriculum_id` | `uuid` | `NULL`, `FOREIGN KEY → public.curriculum(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `color` | `text` | `NULL` |
| `code` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |


### [`public.curriculum`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccurriculum-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `sort_index` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `firebase_id` | `text` | `NULL` |


### [`public.favorite_lesson`](https://github.com/chimple/cuba/wiki/DB-Schema#publicfavorite_lesson-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `lesson_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.lesson(id)` |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.grade`](https://github.com/chimple/cuba/wiki/DB-Schema#publicgrade-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `sort_index` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `test` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |


### [`public.issue_debug`](https://github.com/chimple/cuba/wiki/DB-Schema#publicissue_debug-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `student_id` | `text` | `NULL` |
| `result_id` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `NULL` |


### [`public.language`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclanguage-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `sort_index` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `code` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |


### [`public.lesson`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NULL` |
| `image` | `text` | `NULL` |
| `outcome` | `text` | `NULL` |
| `plugin_type` | `text` | `NULL` |
| `status` | `text` | `NULL` |
| `cocos_subject_code` | `text` | `NULL` |
| `cocos_chapter_code` | `text` | `NULL` |
| `created_by` | `text` | `NULL` |
| `subject_id` | `uuid` | `NULL`, `FOREIGN KEY → public.subject(id)` |
| `target_age_from` | `integer` | `NULL` |
| `target_age_to` | `integer` | `NULL` |
| `language_id` | `uuid` | `NULL`, `FOREIGN KEY → public.language(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `cocos_lesson_id` | `text` | `NULL` |
| `color` | `text` | `NULL` |


### [`public.live_quiz_room`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclive_quiz_room-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `results` | `jsonb` | `NULL` |
| `updated_at` | `timestamp with time zone` | `NULL` |
| `assignment_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.assignment(id)` |
| `class_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.class(id)` |
| `course_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.course(id)` |
| `lesson_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.lesson(id)` |
| `participants` | `ARRAY` | `NULL` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `starts_at` | `timestamp with time zone` | `NOT NULL` |


### [`public.parent_user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicparent_user-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `parent_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `student_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `created_at` | `timestamp with time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `ops_created_by` | `uuid` | `FOREIGN KEY → public.user(id)` |


### [`public.program`](https://github.com/chimple/cuba/wiki/DB-Schema#publicprogram-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NOT NULL` |
| `program_type` | `USER-DEFINED` | `NULL` |
| `implementation_partner` | `text` | `NULL` |
| `funding_partner` | `text` | `NULL` |
| `institute_partner` | `text` | `NULL` |
| `country` | `text` | `NULL` |
| `state` | `text` | `NULL` |
| `district` | `text` | `NULL` |
| `block` | `text` | `NULL` |
| `cluster` | `text` | `NULL` |
| `village` | `text` | `NULL` |
| `institutes_count` | `text` | `NULL` |
| `students_count` | `text` | `NULL` |
| `devices_count` | `text` | `NULL` |
| `start_date` | `date` | `NULL` |
| `end_date` | `date` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `is_deleted` | `boolean` | `NULL` |
| `is_ops` | `boolean` | `NULL` |
| `model` | `text` | `NULL` |


### [`public.program_user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicprogram_user-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `user` | `uuid` | `FOREIGN KEY → public.user(id)` |
| `program_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.program(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `role` | `USER-DEFINED` | `NULL` |
| `is_deleted` | `boolean` | `NOT NULL`, `DEFAULT false` |
| `is_ops` | `boolean` | `NULL` |


### [`public.req_new_school`](https://github.com/chimple/cuba/wiki/DB-Schema#publicreq_new_school-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `user_id` | `uuid` | `FOREIGN KEY → public.user(id)` |
| `name` | `text` | `NULL` |
| `state` | `text` | `NULL` |
| `district` | `text` | `NULL` |
| `city` | `text` | `NULL` |
| `udise_id` | `text` | `NULL` |
| `is_resolved` | `boolean` | `DEFAULT false` |
| `created_at` | `timestamp without time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp without time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `image` | `text` | `NULL` |


### [`public.result`](https://github.com/chimple/cuba/wiki/DB-Schema#publicresult-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `assignment_id` | `uuid` | `FOREIGN KEY → public.assignment(id)` |
| `lesson_id` | `uuid` | `FOREIGN KEY → public.lesson(id)` |
| `school_id` | `uuid` | `FOREIGN KEY → public.school(id)` |
| `score` | `integer` | `NULL` |
| `student_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `correct_moves` | `integer` | `NULL` |
| `time_spent` | `integer` | `NULL` |
| `wrong_moves` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `course_id` | `uuid` | `FOREIGN KEY → public.course(id)` |
| `chapter_id` | `uuid` | `FOREIGN KEY → public.chapter(id)` |
| `class_id` | `uuid` | `FOREIGN KEY → public.class(id)` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.reward`](https://github.com/chimple/cuba/wiki/DB-Schema#publicreward-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `monthly` | `text` | `NULL` |
| `weekly` | `text` | `NULL` |
| `weeklySticker` | `text` | `NULL` |
| `year` | `integer` | `NOT NULL` |


### [`public.rive_reward`](https://github.com/chimple/cuba/wiki/DB-Schema#publicrive_reward-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `accessory_name` | `text` | `NOT NULL` |
| `state_machine` | `text` | `NULL` |
| `state_number_input` | `integer` | `NULL` |
| `animation_name` | `text` | `NOT NULL` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `created_at` | `timestamp without time zone` | `DEFAULT now()` |
| `updated_at` | `timestamp without time zone` | `DEFAULT now()` |
| `state_input_name` | `text` | `NULL` |
| `type` | `public.rive_type` | `NOT NULL`, `DEFAULT 'normal'::rive_type` |
| `max_state_value` | `bigint` | `NOT NULL`, `DEFAULT 8` |


### [`public.saved_queries`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsaved_queries-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp without time zone` | `DEFAULT now()` |
| `query` | `text` | `NOT NULL` |


### [`public.school`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NOT NULL` |
| `group1` | `text` | `NULL` |
| `group2` | `text` | `NULL` |
| `group3` | `text` | `NULL` |
| `image` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `udise` | `text` | `NULL` |
| `group4` | `text` | `NULL` |
| `academic_year` | `text` | `NULL` |
| `language_id` | `uuid` | `FOREIGN KEY → public.language(id)` |
| `student_login_type` | `USER-DEFINED` | `NULL` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `program_id` | `uuid` | `FOREIGN KEY → public.program(id)` |
| `model` | `USER-DEFINED` | `NULL` |
| `address` | `text` | `NULL` |
| `ops_created_by` | `uuid` | `FOREIGN KEY → public.user(id)` |
| `status` | `USER-DEFINED` | `NULL` |
| `key_contacts` | `jsonb` | `NULL` |
| `whatsapp_bot_number` | `text` | `NULL` |


### [`public.school_course`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool_course-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `course_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.course(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `ops_created_by` | `uuid` | `FOREIGN KEY → public.user(id)` |


### [`public.school_data`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool_data-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `school_name` | `text` | `NULL` |
| `district` | `text` | `NULL` |
| `village` | `text` | `NULL` |
| `udise_code` | `text` | `NULL` |
| `state` | `text` | `NULL` |
| `block` | `text` | `NULL` |
| `cluster` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp without time zone` | `DEFAULT now()` |
| `instruction_medium` | `text` | `NULL` |
| `total_teachers` | `integer` | `NULL` |
| `pre_primary_section_available` | `boolean` | `NULL` |
| `school_type` | `text` | `NULL` |
| `classes` | `text` | `NULL` |
| `head_teachers` | `text` | `NULL` |
| `head_teacher` | `text` | `NULL` |
| `country` | `text` | `DEFAULT 'India'` |


### [`public.school_user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool_user-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `school_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.school(id)` |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `role` | `USER-DEFINED` | `NOT NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `ops_created_by` | `uuid` | `FOREIGN KEY → public.user(id)` |


### [`public.special_users`](https://github.com/chimple/cuba/wiki/DB-Schema#publicspecial_users-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `user_id` | `uuid` | `FOREIGN KEY → public.user(id)`, `DEFAULT auth.uid()` |
| `is_deleted` | `boolean` | `NULL` |
| `role` | `USER-DEFINED` | `NULL` |


### [`public.sticker`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsticker-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |


### [`public.subject`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsubject-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `character varying` | `NOT NULL` |
| `image` | `text` | `NULL` |
| `description` | `text` | `NULL` |
| `sort_index` | `integer` | `NULL` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |


### [`public.upload_queue`](https://github.com/chimple/cuba/wiki/DB-Schema#publicupload_queue-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `uploading_user` | `uuid` | `FOREIGN KEY → public.user(id)` |
| `start_time` | `timestamp with time zone` | `NULL` |
| `payload` | `jsonb` | `NOT NULL` |
| `status` | `text` | `DEFAULT 'pending'` |
| `error` | `text` | `NULL` |
| `process_started_at` | `timestamp with time zone` | `DEFAULT now()` |
| `batch_number` | `bigint` | `NULL` |
| `is_locked` | `boolean` | `DEFAULT false` |
| `locked_at` | `timestamp with time zone` | `NULL` |
| `locked_by` | `text` | `NULL` |


### [`public.user`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `name` | `text` | `NULL` |
| `email` | `text` | `NULL` |
| `phone` | `text` | `NULL` |
| `gender` | `text` | `NULL` |
| `image` | `text` | `NULL` |
| `avatar` | `text` | `NULL` |
| `language_id` | `uuid` | `FOREIGN KEY → public.language(id)` |
| `curriculum_id` | `uuid` | `FOREIGN KEY → public.curriculum(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `is_tc_accepted` | `boolean` | `DEFAULT false` |
| `age` | `integer` | `NULL` |
| `grade_id` | `uuid` | `FOREIGN KEY → public.grade(id)` |
| `music_off` | `boolean` | `DEFAULT false` |
| `sfx_off` | `boolean` | `DEFAULT false` |
| `fcm_token` | `text` | `NULL` |
| `student_id` | `text` | `NULL` |
| `firebase_id` | `text` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |
| `is_ops` | `boolean` | `DEFAULT false` |
| `stars` | `integer` | `NULL` |
| `learning_path` | `text` | `NULL` |
| `ops_created_by` | `uuid` |`public.user(id)` |
| `reward` | `text` | `NULL` |


### [`public.user_badge`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser_badge-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `badge_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.badge(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_seen` | `boolean` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.user_bonus`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser_bonus-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `bonus_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.lesson(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_seen` | `boolean` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.user_course`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser_course-1)  

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `course_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.course(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_firebase` | `boolean` | `DEFAULT false` |


### [`public.user_sticker`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser_sticker-1)

| Column Name | Data Type | Constraints / Default |
| :--- | :--- | :--- |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.user(id)` |
| `sticker_id` | `uuid` | `NOT NULL`, `FOREIGN KEY → public.sticker(id)` |
| `created_at` | `timestamp with time zone` | `NOT NULL`, `DEFAULT now()` |
| `updated_at` | `timestamp with time zone` | `DEFAULT now()` |
| `is_deleted` | `boolean` | `DEFAULT false` |
| `id` | `uuid` | `NOT NULL`, `PRIMARY KEY`, `DEFAULT gen_random_uuid()` |
| `is_seen` | `boolean` | `NULL` |
| `is_firebase` | `boolean` | `DEFAULT false` |




> 2. # Database Tables Explained

## `public.announcement`

Stores announcements to be sent to users — for example, notifications about new assignments, upcoming quizzes, reminders.

- **id** — `uuid` — Primary Key, **NOT NULL**, Default: `gen_random_uuid()`.  
  Unique ID for each announcement.

- **title** — `text` — Short headline for the announcement.  
  **Example:** `"Holi Announcement ✅✅✅"`

- **message** — `text` — Detailed body or content of the announcement.  
  **Example:** `"On the event of Holi, we plan to celebrate in the Stadium."`

- **type** — `text` — Category or purpose of the announcement, such as `'assignment'`, `'liveQuiz'`.

- **image_url** — `text` — URL for an optional image to display with the announcement.  
  **Example:** `"https://upload.wikimedia.org/wikipedia/commons/thumb/6/6e/Golde33443.jpg/640px-Golde33443.jpg"`

- **custom_icon** — `text` — Identifier for a custom icon to use instead of a default icon.  
  **Example:** `"ic_stat_test_icon_for_19feb_v_25"`

- **created_at** — `timestamp with time zone` — **NOT NULL**, Default: `now()`.  
  Timestamp indicating when the announcement was created.

- **send_at** — `timestamp with time zone` — Optional scheduled date/time when the announcement should be sent or become visible.

- **target_ids** — `ARRAY` — Array of class IDs that should receive this announcement.  
  **Example:** `[ "ccc55fb6-65cd-40f3-8301-91a4d9aa9bec", "59c52dbd-f920-4873-b548-6b4ebaa17cb1", "ae267303-6afb-4cab-bce9-6109bca82ed8" ]`


---

## `public.assignment`

Stores assignments given to students. Assignments can be regular homework, live quizzes, or any activity that students need to complete within a time window.

This table makes it easy for schools and teachers to track **who created the assignment**, **who should receive it**, and **what lesson or course it belongs to**.

---

- **id** — `uuid` — Primary Key, **NOT NULL**, Default: `gen_random_uuid()`.  
  Unique ID for each assignment record.

- **created_by** — `uuid` — **Foreign Key →** [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  ID of the teacher or admin who created the assignment.

- **starts_at** — `timestamp with time zone` — **NOT NULL**, Default: `now()`.  
  The date and time when the assignment becomes active and visible to students.

- **ends_at** — `timestamp with time zone` — Due date for the assignment.  
  Defines when the assignment must be played by the student. After this timestamp, the assignment is considered **closed** and students can no longer play the assignment.

- **is_class_wise** — `boolean` — **NOT NULL**, Default: `false`.  
  If `true`, the assignment is sent to an entire class; if `false`, it can be sent to specific students only.

- **class_id** — `uuid` — **NOT NULL**, **Foreign Key →** [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass).  
  The class this assignment is linked to.

- **school_id** — `uuid` — **NOT NULL**, **Foreign Key →** [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool).  
  The school that owns this assignment record.

- **lesson_id** — `uuid` — **NOT NULL**, **Foreign Key →** [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson).  
  The lesson content that this assignment refers to.

- **type** — `text` — Type or category of assignment.  
  Examples include `'assignment'`, `'liveQuiz'`.

- **created_at** — `timestamp with time zone` — **NOT NULL**, Default: `now()`.  
  The timestamp when the assignment was created.

- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Tracks the last time this assignment was updated.

- **is_deleted** — `boolean` — Default: `false`.  
  Soft-delete flag — if `true`, the assignment is hidden but not permanently removed from the database.

- **chapter_id** — `uuid` — **Foreign Key →** [`public.chapter(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter).  
  The chapter to which this assignment belongs, if applicable.

- **course_id** — `uuid` — **Foreign Key →** [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse).  
  The course related to this assignment, if relevant.

- **source** — `text` — The source of creation for the assignment, e.g., `'chatbot'`.

- **firebase_id** — `text` — ID of the assignment in Firebase, if this assignment was synced from Firebase.

- **is_firebase** — `boolean` — Default: `false`.  
  `true` if this record was imported or synced from Firebase.

- **batch_id** — `text` — Optional batch identifier for grouped assignments.  
  Used to group multiple assignments that were created in one action. Enables tracking assignment sets and generating deep links that point to grouped assignments.


---
## `public.assignment_cart`

Temporary storage for a user’s selected lessons before assigning them — like a draft workspace for a teacher.

- **id** — `uuid` — Unique ID for this cart. Also FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser); links the cart to its owner.
- **created_at** — `timestamp with time zone` — When the cart was created.
- **is_deleted** — `boolean` — Marks the cart as soft-deleted if `true`.
- **lessons** — `text` — Stores the list of lesson IDs in the cart (usually a JSON array).
- **updated_at** — `timestamp without time zone` — Last time the cart was updated.
- **is_firebase** — `boolean` — `true` if the cart was synced from Firebase.


---

## `public.assignment_user`

Links an assignment to individual students — tracks which student gets which work.

- **id** — `uuid` — Unique ID for this link record.
- **assignment_id** — `uuid` — FK → [`public.assignment(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment); the assignment being given.
- **user_id** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser); the **student’s ID** — the student who the teacher assigned this assignment to.
- **created_at** — `timestamp with time zone` — When this link was created.
- **updated_at** — `timestamp with time zone` — When this link was last updated.
- **is_deleted** — `boolean` — Soft-delete flag.
- **is_firebase** — `boolean` — `true` if synced from Firebase.


---

## `public.auto_chatbot`

Stores automated chatbot tasks — used for scheduling tasks and messages **school-wise**.

- **id** — `uuid` — Unique ID for this chatbot task.
- **school_id** — `uuid` — FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool); identifies **which school** this task belongs to for scheduling.
- **task_data** — `jsonb` — Stores the JSON details for the chatbot’s actions for that school — like timing, content, and rules.<br>
  **Example:** `[ {"tasks": {"0": ["sendReports", "reminder"], "1": ["assign", "sendReports"], "2": ["sendReports"], "3": ["assign"], "4": [], "5": [], "6": []}, "assignPerDay": null, "maxAssignmentPerDay": 8, "programDurationInWeeks": 10}]`
- **created_at** — `timestamp with time zone` — When the task was created.
- **updated_at** — `timestamp with time zone` — When it was last updated.
- **is_deleted** — `boolean` — Marks the task as soft-deleted if `true`.


---

## `public.badge`

Stores details about badges for gamification — to reward students.

- **id** — `uuid` — Unique ID for this badge.
- **name** — `character varying` — **Badge name** — what the badge is called.
- **image** — `text` — URL for the badge image.
- **description** — `text` — Description **about the badge** — what it means or how to earn it.
- **created_at** — `timestamp with time zone` — When the badge was created.
- **updated_at** — `timestamp with time zone` — When it was last updated.
- **is_deleted** — `boolean` — Soft-delete flag.


---

## `public.chapter`

Stores **course chapters** — each chapter is a section of a course that contains multiple lessons.

- **id** — `uuid`  
  Unique ID for the chapter.  
  **Primary Key**, **NOT NULL**, Default: `gen_random_uuid()`.  
  _Example:_ `5f7e5b88-1b62-4f27-b6ec-7a9bbcd90b22`

- **name** — `text`  
  Title of the chapter.  
  _Example:_ `"Fractions and Decimals"`

- **image** — `text`  
  URL of an image representing the chapter.  
  _Example:_ `https://cdn.example.com/images/chapter1.png`

- **course_id** — `uuid`  
  References the course this chapter belongs to.  
  **Foreign Key →** [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse)  
  _Example:_ `c9a8f8d2-6e34-4c12-9b0f-3e60b6b9e8ab`

- **sort_index** — `integer`  
  Defines the order of the chapter **within the course**.  
  Starts from **0** (first chapter = 0, second = 1, ...).  
  _Example:_ `0`

- **sub_topics** — `text`  
  Serialized list of sub-topics under this chapter.  
  _Example:_ `["Fractions Basics", "Adding Fractions"]`

- **created_at** — `timestamp with time zone`  
  When the chapter was created.  
  **NOT NULL**, Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **updated_at** — `timestamp with time zone`  
  When the chapter was last updated.  
  Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **is_deleted** — `boolean`  
  Soft delete flag — `true` means this chapter is hidden but not removed.  
  Default: `false`



---

## `public.chapter_lesson`

Links lessons to chapters — defines which lessons belong to which chapters, and in what order.

- **id** — `uuid`  
  Unique ID for this mapping.  
  **Primary Key**, **NOT NULL**, Default: `gen_random_uuid()`  
  _Example:_ `1c2e7d2f-6df2-42a8-b4ee-61eb2329fabb`

- **lesson_id** — `uuid`  
  Lesson being linked to the chapter.  
  **NOT NULL**, **Foreign Key →** [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson)  
  _Example:_ `9b91b22e-4668-4ae1-8f26-123b5e4c5678`

- **chapter_id** — `uuid`  
  Chapter the lesson is linked to.  
  **NOT NULL**, **Foreign Key →** [`public.chapter(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter)  
  _Example:_ `5f7e5b88-1b62-4f27-b6ec-7a9bbcd90b22`

- **sort_index** — `integer`  
  Defines the lesson’s order within the chapter.  
  Starts from **0** (first lesson = 0).  
  _Example:_ `1`

- **created_at** — `timestamp with time zone`  
  When this link was created.  
  **NOT NULL**, Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **updated_at** — `timestamp with time zone`  
  When this link was last updated.  
  Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **is_deleted** — `boolean`  
  Soft delete flag — `true` means the record is marked as deleted (logically removed) but is **not physically deleted** from the database.  
  Default: `false`


---

## `public.chapter_links`

Stores **external links** related to chapters — for example, **QR** links.

- **id** — `uuid`  
  Unique ID for the external link.  
  **Primary Key**, **NOT NULL**, Default: `gen_random_uuid()`  
  _Example:_ `2e46b055-f42b-43b8-9b2c-9f1e5e84ec98`

- **created_at** — `timestamp with time zone`  
  When the link was created.  
  **NOT NULL**, Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **chapter_id** — `uuid`  
  Chapter this link is associated with.  
  **Foreign Key →** [`public.chapter(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter)  
  _Example:_ `5f7e5b88-1b62-4f27-b6ec-7a9bbcd90b22`

- **link** — `text`  
  The external URL or resource link.  
  _Example:_ `https://www.youtube.com/watch?v=dQw4w9WgXcQ`

- **curriculum_id** — `uuid`  
  The curriculum this link and chapter is related to.  
  **Foreign Key →** [`public.curriculum(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccurriculum)  
  _Example:_ `f8c2765a-5d1d-47d5-8d47-1e897e3219e3`

- **course_id** — `uuid`  
  The course this link and chapter is related to.  
  **Foreign Key →** [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse)  
  _Example:_ `c9a8f8d2-6e34-4c12-9b0f-3e60b6b9e8ab`

- **grade_id** — `uuid`  
  The grade level this link is related to.  
  **Foreign Key →** [`public.grade(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicgrade)  
  _Example:_ `2a6db1c3-b421-4dc5-8ee0-71d1f65bd2e0`

- **updated_at** — `timestamp without time zone`  
  When the link was last updated.  
  Default: `now()`  
  _Example:_ `2025-07-02T12:34:56Z`

- **is_deleted** — `boolean`  
  Soft delete flag — `true` means the record is marked as deleted (logically removed) but is **not physically deleted** from the database.  
  Default: `false`


---

##  `public.chatbot`

Stores general chatbot configuration and payload data.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`
- **updated_at** — `timestamp with time zone` — Default: `now()`
- **is_deleted** — `boolean` — Default: `false`
- **chatbot_doc** — `jsonb` — JSON document for chatbot logic.
- **phonenumber** — `text` — NOT NULL. Associated phone number(Example., `919876543210`).

---

## `public.class`

Stores each class within a school.  
Classes must follow the naming convention: **number + optional section** — for example, `'1'`, `'1A'`, `'2B'`.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for the class.
- **name** — `text` — NOT NULL. Name of the class, following the format above.  
  _Example: `'1'`, `'1A'`, `'2B'`_
- **image** — `text` — Optional image/icon URL for the class.  
  _Example: `'https://cdn.schoolapp.com/class-1A.png'`_
- **school_id** — `uuid` — NOT NULL. FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool).  
  Which school owns this class.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When the class was created.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last updated timestamp.
- **is_deleted** — `boolean` — Default: `false`.  
  Soft delete — `true` means the class is hidden but remains in the DB.
- **firebase_id** — `text` — If synced with Firebase, the Firebase ID.
- **is_firebase** — `boolean` — Default: `false`.  
  `true` if imported/synced from Firebase.
- **status** — `text` — Default: `'active'`.  
  _Example: `'active'` means currently running; `'migrated'` means the class has moved to the next academic year, and a new `'active'` class replaces it._
- **is_ops** — `boolean` — Default: `false`.  
  Marks if the class was created by the operations/admin team.
- **standard** — `text` — The grade level for this class.  
  _Example: `'1'`, `'2'`_
- **academic_year** — `text` — The academic year this class belongs to.  
  _Example: `'2024-2025'`_
- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  Which ops user created it.
- **group_id** — `text` — WhatsApp group ID for this class.  
  _Example: `'12034567890-123456789@g.us'`_

---

## `public.class_course`

Connects a class to its courses.  
For example, **Class 1A → English**, **Maths**, **Science**.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.
- **class_id** — `uuid` — NOT NULL. FK → [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass).  
  The class that has this course.
- **course_id** — `uuid` — NOT NULL. FK → [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse).  
  The course being taught.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.
- **updated_at** — `timestamp with time zone` — Default: `now()`.
- **is_deleted** — `boolean` — Default: `false`.
- **is_firebase** — `boolean` — Default: `false`.
- **is_ops** — `boolean` — Default: `false`.
- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  The ops/admin user who linked this course.

---

## `public.class_invite_code`

Holds invite codes students can use to join a class.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.
- **code** — `integer` — NOT NULL. 6-digit numeric code.  
  Students enter this to join a class.  
  _Example: `123456`_
- **expires_at** — `timestamp with time zone` — NOT NULL. When the code expires.  
  After this time, the code won’t work.
- **class_id** — `uuid` — NOT NULL. FK → [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass).  
  The class this code is for.
- **is_class_code** — `boolean` — Default: `true`. Marks that this code is class-level.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.
- **updated_at** — `timestamp with time zone` — Default: `now()`.
- **is_deleted** — `boolean` — Default: `false`.
- **is_firebase** — `boolean` — Default: `false`.

---

## `public.class_user`

Maps users to classes, defining **what role** they play.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.
- **class_id** — `uuid` — NOT NULL. FK → [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass).  
  The class they belong to.
- **user_id** — `uuid` — NOT NULL. FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  The user — could be a **student**, **teacher**, or **parent**.
- **role** — `USER-DEFINED` — NOT NULL. Defines the user’s role in this class.  
  _Examples:_  
  - `'student'` → a learner enrolled in this class  
  - `'teacher'` → the teacher who manages this class  
  - `'parent'` → linked parent/guardian for a student
- **created_at** — `timestamp with time zone` — Default: `now()`. When they were linked.
- **updated_at** — `timestamp with time zone` — Default: `now()`. Last update.
- **is_deleted** — `boolean` — Default: `false`. Soft delete flag.
- **is_firebase** — `boolean` — Default: `false`. `true` means the record came from Firebase.
- **is_ops** — `boolean` — Default: `false`. Marks if added by ops team.
- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  Ops user who added the record, if applicable.

_Example:_  
_A student `Amit` (`user_id`) is linked as `'student'` to Class `1A`.  
His mother `Meera` (`user_id`) might be linked with the same `class_id` but as `'parent'`.  
The teacher `Mrs. Sharma` (`user_id`) is linked with the same `class_id` as `'teacher'`._

---

##  `public.connector_users`

Stores user information for a connector service.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`
- **email** — `text` — NOT NULL, UNIQUE. User’s email which is there in user table(Example., `abc@gmail.com`).
- **created_at** — `timestamp with time zone` — Default: `now()`

---


## `public.course`

Stores details about courses — each course groups **chapters** and **lessons** under a subject and grade.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for this course.
- **name** — `character varying` — NOT NULL. Name of the course.  
  _Example: `'English'`, `'Maths'`_
- **image** — `text` — URL for an optional course image.  
  _Example: `'https://cdn.schoolapp.com/courses/english-5.png'`_
- **description** — `text` — Short description of what the course covers.  
  _Example: `'Covers grammar, comprehension, and writing skills for Grade 5.'`_
- **sort_index** — `integer` — Used to order courses in the app UI.  
  Starts from `0` and increments.
- **subject_id** — `uuid` — FK → [`public.subject(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsubject).  
  Links to the subject this course belongs to.
- **grade_id** — `uuid` — FK → [`public.grade(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicgrade).  
  Defines which grade/standard this course is for.
- **curriculum_id** — `uuid` — FK → [`public.curriculum(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccurriculum).  
  Which curriculum this course follows.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When this course was created.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last time the course was updated.
- **is_deleted** — `boolean` — Default: `false`.  
  `true` means soft-deleted — but still in the database.
- **color** — `text` — A hex color code for UI styling.  
  _Example: `'#FF5733'`_
- **code** — `text` — Unique short code for the course.  
  _Example: `'ENG-G5-2025'`_
- **firebase_id** — `text` — Unique ID if this course was synced from Firebase.

---

## `public.curriculum`

Stores details about educational **curricula** — for example, **NCERT**, **State Board**, or **Karnataka**.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for the curriculum.
- **name** — `character varying` — NOT NULL. Name of the curriculum.  
  _Example: `'NCERT'`, `'Maharashtra State Board'`_
- **image** — `text` — URL for an optional icon or logo.  
  _Example: `'https://cdn.schoolapp.com/curricula/ncert.png'`_
- **description** — `text` — Short description about this curriculum.  
  _Example: `'Central Board syllabus for Indian schools.'`_
- **sort_index** — `integer` — Used for ordering in UI lists.  
  Starts at `0` and increments.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When the curriculum was added.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last time it was updated.
- **is_deleted** — `boolean` — Default: `false`.  
  `true` means the record is soft-deleted.
- **firebase_id** — `text` — Firebase ID if synced.

---

## `public.favorite_lesson`

Maps which lessons a user has marked as favorite — for faster access later.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for the favorite record.
- **lesson_id** — `uuid` — NOT NULL. FK → [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson).  
  Lesson that’s marked favorite.  
  _Example: `'9b1b2a73-54d3-4321-b1a2-7e9b2a3c4f5d'`_
- **user_id** — `uuid` — NOT NULL. FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  User who favorited this lesson.
- **created_at** — `timestamp with time zone` — Default: `now()`.  
  When it was favorited.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  When last updated.
- **is_deleted** — `boolean` — Default: `false`.  
  `true` = soft deleted, still stored.
- **is_firebase** — `boolean` — Default: `false`.  
  If synced from Firebase.

---

## `public.grade`

Stores school grades — `Grade 1`, `Grade 2` etc.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique grade ID.
- **name** — `character varying` — NOT NULL. Grade name.  
  _Example: `'Grade 2'`_
- **image** — `text` — URL for a grade icon.  
  _Example: `'https://cdn.schoolapp.com/grades/grade-2.png'`_
- **description** — `text` — Short description.  
  _Example: `'Basic level for students aged 6-7'`_
- **sort_index** — `integer` — UI order. Starts from `0`.  
  _Example: `0` for `Grade 1`, `1` for `Grade 2`._
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When created.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last update timestamp.
- **is_deleted** — `boolean` — Default: `false`.  
  `true` means hidden.
- **test** — `text` — Optional test/debug field.
- **firebase_id** — `text` — Firebase ID if synced.

---

## `public.issue_debug`

Helps devs track bugs — stores debug data for user-reported issues.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for the debug record.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When the log was created.
- **student_id** — `text` — ID of the affected student.  
  _Example: `'ab959b86-fb41-494b-89d9-99f71abc0828'`_
- **result_id** — `text` — Related result ID.  
  _Example: `'a8d5414c-6d9c-4eae-9cd7-a70782ebba08'`_
- **firebase_id** — `text` — Firebase ID if synced.
- **is_firebase** — `boolean` — `true` = synced from Firebase.

---

## `public.language`

Defines all languages offered for content, quizzes, or the app itself.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique ID for the language.
- **name** — `character varying` — NOT NULL. Language name.  
  _Example: `'English'`, `'ಕನ್ನಡ'`_
- **image** — `text` — Flag or icon.  
  _Example: `'https://cdn.schoolapp.com/flags/en.png'`_
- **description** — `text` — Short info.  
  _Example: `'English language for all modules'`_
- **sort_index** — `integer` — UI display order. Starts from `0`.  
  _Example: `0` for `'English'`, `1` for `'Hindi'`._
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  When added.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last update timestamp.
- **is_deleted** — `boolean` — Default: `false`.  
  Soft delete flag.
- **code** — `text` — Language code (ISO).  
  _Example: `'en'`, `'hi'`, `'kn'`_
- **firebase_id** — `text` — Firebase ID if any.

---

## `public.lesson`

Stores lessons — e.g., alphabets, addition, activities for students.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique lesson ID.
- **name** — `text` — Name of the lesson.  
  _Example: `'Addition Basics'`_
- **image** — `text` — URL for thumbnail.  
  _Example: `'https://cdn.schoolapp.com/lessons/addition-basics.png'`_
- **outcome** — `text` — Learning goal.  
  _Example: `'Students understand basic addition up to 20'`_
- **plugin_type** — `text` — How it runs.  
  _Example: `'cocos'`_
- **status** — `text` — Status flag.  
  _Example: `'approved'`_
- **cocos_subject_code** — `text` — Cocos-specific code.
  _Example: `'en'`_
- **cocos_chapter_code** — `text` — Cocos-specific code.
  _Example: `'en00'`_
- **created_by** — `text` — Author or creator.  
  _Example: `'teacher_abc'`_
- **subject_id** — `uuid` — FK → [`public.subject(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsubject).  
  Subject it belongs to.
- **target_age_from** — `integer` — Minimum age.  
  _Example: `5`_
- **target_age_to** — `integer` — Maximum age.  
  _Example: `7`_
- **language_id** — `uuid` — FK → [`public.language(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclanguage).  
  Lesson language.
- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`.  
  Created on.
- **updated_at** — `timestamp with time zone` — Default: `now()`.  
  Last updated.
- **is_deleted** — `boolean` — Default: `false`.  
  Soft delete flag.
- **cocos_lesson_id** — `text` — Cocos ID if linked.
  _Example: `'en0005'`_
- **color** — `text` — UI color hex.  
  _Example: `'#33CCFF'`_

---

## `public.live_quiz_room`

Stores live quiz room details for students doing quizzes together or individual.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`.  
  Unique quiz room ID.
- **created_at** — `timestamp with time zone` — Default: `now()`.  
  When quiz room was created.
- **results** — `jsonb` — JSON result map.  
  _Example: `{ "student1": 10, "student2": 8 }`_
- **updated_at** — `timestamp with time zone` — Last updated timestamp.
- **assignment_id** — `uuid` — NOT NULL. FK → [`public.assignment(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment).  
  Assignment or quiz this room or session belongs to.
- **class_id** — `uuid` — NOT NULL. FK → [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass).  
  Class doing this quiz.
- **course_id** — `uuid` — NOT NULL. FK → [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse).  
  Related course.
- **lesson_id** — `uuid` — NOT NULL. FK → [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson).  
  Lesson of the quiz.
- **participants** — `ARRAY` — List of participant IDs.  
  _Example: `['d0f73c0f-cf9e-4676-b147-b87104e5708f', 'd0f73c0f-cf9e-4676-b147-b87104e5708f']`_
- **is_deleted** — `boolean` — Default: `false`.  
  Soft delete flag.
- **school_id** — `uuid` — NOT NULL. FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool).  
  School that ran the quiz.
- **starts_at** — `timestamp with time zone` — NOT NULL.  
  Start time of the quiz room.  
  _Example: `'2025-07-03T12:00:00Z'`_

---

##  `public.parent_user`
Links parent users to their children (students).  
One row means one parent–child relationship.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this parent-child link.
  _Example: `'b1a2c3d4-5678-90ef-abcd-1234567890ab'`_

- **parent_id** — `uuid` — NOT NULL. FK → (parent) [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  The parent’s user ID.  
  _Example: `'1e2d3c4b-5678-90ab-cdef-1234567890ab'`_

- **student_id** — `uuid` — NOT NULL. FK → (student) [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser).  
  The child’s user ID.  
  _Example: `'2f3e4d5c-6789-01bc-def0-2345678901bc'`_

- **created_at** — `timestamp with time zone` — Default: `now()`  
  When this parent-child link was created.
  _Example: `'2024-07-01T12:00:00+00:00'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update time for this link.
  _Example: `'2024-07-02T09:30:00+00:00'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag. `true` means hidden, not removed from DB.
  _Example: `false`_

- **is_firebase** — `boolean` — Default: `false`  
  `true` means synced from Firebase.
  _Example: `false`_

- **is_ops** — `boolean` — Default: `false`  
  `true` if created by an operations user.
  _Example: `false`_

- **ops_created_by** — `uuid` — FK → `public.user(id)`(https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The ops user who created this link.
  _Example: `'3c4d5e6f-7890-12ab-cdef-3456789012cd'`_


---

##  `public.program`
Stores information about high-level educational programs or initiatives.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this program.  
  _Example: `'a1b2c3d4-5678-90ab-cdef-1234567890ab'`_

- **name** — `text` — NOT NULL. The name of the program.  
  _Example: `'Digital Learning Initiative 2024'`_

- **program_type** — `USER-DEFINED` — The type of program.  
  _Example: `'Government'`, `'CSR'`, `'private'`_

- **implementation_partner** — `text` — Organization that implements the program.  
  _Example: `'ABC Foundation'`_

- **funding_partner** — `text` — Organization providing funding.  
  _Example: `'XYZ Bank CSR'`_

- **institute_partner** — `text` — Related educational institute or training partner.  
  _Example: `'DEF University'`_

- **country** — `text` — Country where the program is active.  
  _Example: `'India'`_

- **state** — `text` — State/region of the program.  
  _Example: `'Karnataka'`_

- **district** — `text` — District of operation.  
  _Example: `'Bangalore Urban'`_

- **block** — `text` — Sub-district block.  
  _Example: `'Block A'`_

- **cluster** — `text` — Specific cluster under the block.  
  _Example: `'Cluster 3'`_

- **village** — `text` — Village or community covered.  
  _Example: `'Marathahalli'`_

- **institutes_count** — `text` — Number of institutes covered.  
  _Example: `'15'`_

- **students_count** — `text` — Number of students enrolled.  
  _Example: `'2500'`_

- **devices_count** — `text` — Number of devices deployed.  
  _Example: `'500'`_

- **start_date** — `date` — Start date of the program.  
  _Example: `'2024-06-01'`_

- **end_date** — `date` — End date of the program.  
  _Example: `'2025-05-31'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When the program record was created.
  _Example: `'2024-07-01T12:00:00+00:00'`_

- **updated_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  Last updated.
  _Example: `'2024-07-02T12:00:00+00:00'`_

- **is_deleted** — `boolean` — Soft delete flag.  
  `true` means hidden but not removed.
  _Example: `false`_

- **is_ops** — `boolean` — `true` if created by ops user.
  _Example: `false`_

- **model** — `text` — The operating model or delivery model.  
  _Example: `'Hybrid'`_

---

##  `public.program_user`
Links users to specific programs and defines their role in that program.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this link.  
  _Example: `'9f8e7d6c-5432-10ab-cdef-0987654321ab'`_

- **user** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The user who is part of the program.  
  _Example: `'123e4567-e89b-12d3-a456-426614174000'`_

- **program_id** — `uuid` — NOT NULL. FK → [`public.program(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicprogram)  
  The program they are linked to.  
  _Example: `'a1b2c3d4-5678-90ab-cdef-1234567890ab'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this link was created.  
  _Example: `'2024-07-01T12:00:00+00:00'`_

- **updated_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this link was last updated.  
  _Example: `'2024-07-02T12:30:00+00:00'`_

- **role** — `USER-DEFINED` — User’s role within the program.  
  _Example: `'program_manager'`, `'field_coordinator'`_

  **`program_manager`** — A manager responsible for a program.  
  - Has access only to the schools that are connected to the program they manage  
  - Cannot access schools outside of the program scope  

  **`field_coordinator`** — A coordinator working under a program.  
  - Assigned to specific schools within a block  
  - Has access only to the schools they are directly assigned to  

- **is_deleted** — `boolean` — NOT NULL, Default: `false`  
  Soft delete flag — `true` means marked deleted but kept for history.  
  _Example: `false`_

- **is_ops** — `boolean` — `true` if this link was added by an ops user.  
  _Example: `false`_

---

##  `public.req_new_school`
Stores requests from users to add a new school — used for moderation before approval.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this request.  
  _Example: `'abc12345-def6-7890-gh12-ijklmnopqrst'`_

- **user_id** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The user who made the request.  
  _Example: `'123e4567-e89b-12d3-a456-426614174000'`_

- **name** — `text` — Name of the requested school.  
  _Example: `'Government Primary School No. 5'`_

- **state** — `text` — State where the school is located.  
  _Example: `'Maharashtra'`_

- **district** — `text` — District where the school is located.  
  _Example: `'Pune'`_

- **city** — `text` — City or town of the school.  
  _Example: `'Pimpri-Chinchwad'`_

- **udise_id** — `text` — The UDISE ID if provided.  
  _Example: `'27251400105'`_

- **is_resolved** — `boolean` — Default: `false`  
  `true` means this request has been reviewed and handled.  
  _Example: `false`_

- **created_at** — `timestamp without time zone` — Default: `now()`  
  When the request was made.  
  _Example: `'2024-07-02T09:15:00'`_

- **updated_at** — `timestamp without time zone` — Default: `now()`  
  When the request was last updated.  
  _Example: `'2024-07-03T10:00:00'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete — if `true`, this request is hidden but not removed.  
  _Example: `false`_

- **image** — `text` — URL to an image or document uploaded with the request.  
  _Example: `'https://mycdn.com/uploads/request-doc.png'`_

---

##  `public.result`
Stores the outcome of a student’s lesson or assignment attempt — tracks score, time, and performance.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique result record ID.  
  _Example: `'789e1234-ab56-7890-cd12-efgh34567890'`_

- **assignment_id** — `uuid` — FK → [`public.assignment(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicassignment)  
  Assignment this result belongs to (if applicable).  
  _Example: `'111e2222-ab33-4444-bc55-666677778888'`_

- **lesson_id** — `uuid` — FK → [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson)  
  The lesson the student played.  
  _Example: `'222e3333-bb44-5555-cc66-777788889999'`_

- **school_id** — `uuid` — FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool)  
  School the student belonged to during this attempt.  
  _Example: `'333e4444-cc55-6666-dd77-888899990000'`_

- **score** — `integer` — The score achieved by the student.  
  _Example: `85`_

- **student_id** — `uuid` — NOT NULL, FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The student who attempted the lesson.  
  _Example: `'444e5555-dd66-7777-ee88-999900001111'`_

- **correct_moves** — `integer` — Number of correct actions/answers.  
  _Example: `15`_

- **time_spent** — `integer` — Total time spent, in seconds.  
  _Example: `300` (5 minutes)_

- **wrong_moves** — `integer` — Number of wrong answers/moves.  
  _Example: `2`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this result was recorded.  
  _Example: `'2024-07-02T11:45:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  When this result was last updated.  
  _Example: `'2024-07-02T11:50:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag — `true` means hidden, not removed.  
  _Example: `false`_

- **course_id** — `uuid` — FK → [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse)  
  Related course.  
  _Example: `'555e6666-ee77-8888-ff99-000011112222'`_

- **chapter_id** — `uuid` — FK → [`public.chapter(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicchapter)  
  Related chapter.  
  _Example: `'666e7777-ff88-9999-aa00-111122223333'`_

- **class_id** — `uuid` — FK → [`public.class(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicclass)  
  Class the student was enrolled in.  
  _Example: `'777e8888-gg99-0000-bb11-222233334444'`_

- **firebase_id** — `text` — Firebase ID if synced.  
  _Example: `'firebase_result_123456'`_

- **is_firebase** — `boolean` — Default: `false`  
  `true` if this result came from Firebase sync.  
  _Example: `true`_

---

##  `public.reward`
Stores periodic reward info for gamification — like weekly/monthly rewards.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique reward record ID.  
  _Example: `'abc12345-def6-7890-gh12-ijk345678901'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this reward entry was created.  
  _Example: `'2025-07-02T09:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last time this reward entry was updated.  
  _Example: `'2025-07-02T09:30:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag — `true` means hidden, not removed.  
  _Example: `false`_

- **monthly** — `text` — Info or ID for the monthly bonus reward.  
  _Example: `      {"monthly": {"1": [{"id": "0bddcc47-1d7d-438d-a612-a7ba233cb205", "type": "bonus"}], "2": [{"id": "49603369-0db7-4949-bdfb-7d3b4697eab3", "type": "bonus"}], "3": [{"id": "e538cc03-b136-48b2-9af8-45f7a425311b", "type": "bonus"}], "4": [{"id": "e5f0a1fa-6058-4703-aaa4-ad5c46b37261", "type": "bonus"}], "5": [{"id": "510f02bb-ecb3-4320-b7c1-1be81bf94013", "type": "bonus"}], "6": [{"id": "b06fa520-72e6-4ee3-9fd5-236640d30db2", "type": "bonus"}], "7": [{"id": "89a937d7-84da-484d-a494-1b3f1e91fef9", "type": "bonus"}], "8": [{"id": "94abe5bf-f7f4-4d31-a5cf-6795090e0246", "type": "bonus"}], "9": [{"id": "5e7eb19a-0cf0-4436-b4b1-f544ad90560e", "type": "bonus"}], "10": [{"id": "5f0b5e59-9268-4722-8a89-a8b3971d2b7b", "type": "bonus"}], "11": [{"id": "26105b58-8872-4c5d-986b-fd08cc5632c4", "type": "bonus"}], "12": [{"id": "cf1be8c5-8422-404d-b49c-18224034bf92", "type": "bonus"}]}}}`_

- **weekly** — `text` — Info or ID for the weekly badge reward.  
  _Example: `      {"weekly": {"1": [{"id": "0bddcc47-1d7d-438d-a612-a7ba233cb205", "type": "badge"}], "2": [{"id": "49603369-0db7-4949-bdfb-7d3b4697eab3", "type": "badge"}], "3": [{"id": "e538cc03-b136-48b2-9af8-45f7a425311b", "type": "badge"}], "4": [{"id": "e5f0a1fa-6058-4703-aaa4-ad5c46b37261", "type": "badge"}], "5": [{"id": "510f02bb-ecb3-4320-b7c1-1be81bf94013", "type": "badge"}], "6": [{"id": "b06fa520-72e6-4ee3-9fd5-236640d30db2", "type": "badge"}], "7": [{"id": "89a937d7-84da-484d-a494-1b3f1e91fef9", "type": "badge"}], "8": [{"id": "94abe5bf-f7f4-4d31-a5cf-6795090e0246", "type": "badge"}], "9": [{"id": "5e7eb19a-0cf0-4436-b4b1-f544ad90560e", "type": "badge"}], "10": [{"id": "5f0b5e59-9268-4722-8a89-a8b3971d2b7b", "type": "badge"}], "11": [{"id": "26105b58-8872-4c5d-986b-fd08cc5632c4", "type": "badge"}], "12": [{"id": "cf1be8c5-8422-404d-b49c-18224034bf92", "type": "badge"}]}}}`_

- **weeklySticker** — `text` — Info or ID for the weekly sticker reward.  
  _Example: `'      {"weeklySticker": {"1": [{"id": "0bddcc47-1d7d-438d-a612-a7ba233cb205", "type": "sticker"}], "2": [{"id": "49603369-0db7-4949-bdfb-7d3b4697eab3", "type": "sticker"}], "3": [{"id": "e538cc03-b136-48b2-9af8-45f7a425311b", "type": "sticker"}], "4": [{"id": "e5f0a1fa-6058-4703-aaa4-ad5c46b37261", "type": "sticker"}], "5": [{"id": "510f02bb-ecb3-4320-b7c1-1be81bf94013", "type": "sticker"}], "6": [{"id": "b06fa520-72e6-4ee3-9fd5-236640d30db2", "type": "sticker"}], "7": [{"id": "89a937d7-84da-484d-a494-1b3f1e91fef9", "type": "sticker"}], "8": [{"id": "94abe5bf-f7f4-4d31-a5cf-6795090e0246", "type": "sticker"}], "9": [{"id": "5e7eb19a-0cf0-4436-b4b1-f544ad90560e", "type": "sticker"}], "10": [{"id": "5f0b5e59-9268-4722-8a89-a8b3971d2b7b", "type": "sticker"}], "11": [{"id": "26105b58-8872-4c5d-986b-fd08cc5632c4", "type": "sticker"}], "12": [{"id": "cf1be8c5-8422-404d-b49c-18224034bf92", "type": "sticker"}]}}}'`_

- **year** — `integer` — NOT NULL. The year these rewards apply to.  
  _Example: `2025`_


---


## `public.rive_reward`
Stores metadata for Rive animation rewards such as accessories, states, and animations used in the app.

- **id** — `uuid` — **Primary Key**, NOT NULL, Default: `extensions.uuid_generate_v4()`  
  Unique identifier for each reward entry.  
  _Example: `'bccb729a-299b-48ff-af5a-5bd1e476dde6'`_

- **accessory_name** — `text` — NOT NULL  
  Name of the accessory or item associated with the Rive animation.  
  _Example: `'YellowHat'`_

- **state_machine** — `text`  
  Name of the Rive state machine controlling animation logic.  
  _Example: `'State Machine 3'`_

- **state_number_input** — `integer`  
  Numeric input value representing a particular animation state.  
  _Example: `1`_

- **animation_name** — `text` — NOT NULL  
  Name of the animation sequence used in Rive.  
  _Example: `'idh1'`_

- **is_deleted** — `boolean` — Default: `false`  
  Marks a reward as soft-deleted without removing it from the database.  
  _Example: `false`_

- **created_at** — `timestamp without time zone` — Default: `now()`  
  Timestamp when the reward entry was created.  
  _Example: `'2025-09-10 10:16:04.454505'`_

- **updated_at** — `timestamp without time zone` — Default: `now()`  
  Timestamp when the reward entry was last updated.  
  _Example: `'2025-09-10 10:16:04.454505'`_

- **state_input_name** — `text`  
  The name of the state input in the Rive file, usually matching a numeric control parameter.  
  _Example: `'Number 2'`_

- **type** — `public.rive_type` — NOT NULL, Default: `'normal'::rive_type`  
  The category or type of reward, referencing a custom PostgreSQL enum (`rive_type`).  
  _Example: `'celebrating'`_

- **max_state_value** — `bigint` — NOT NULL, Default: `8`  
  The maximum possible state value used in the Rive animation input.  
  _Example: `31`_

---


##  `public.saved_queries`
Stores saved SQL queries — used by admins or devs to reuse handy scripts.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for the saved query.  
  _Example: `'xyz7890a-bc12-34de-fg56-hijk78901234'`_

- **created_at** — `timestamp without time zone` — Default: `now()`  
  When this query was saved.  
  _Example: `'2025-07-02 09:15:00'`_

- **query** — `text` — NOT NULL. The actual SQL text.  
  _Example: `'SELECT * FROM public.user WHERE is_deleted = false;'`_


---

##  `public.school`
Stores information about schools — a key entity for managing students, teachers, and classes.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique school ID.  
  _Example: `'school-1234-5678-90ab-cdef12345678'`_

- **name** — `text` — NOT NULL. School name.  
  _Example: `'St. Mary High School'`_

- **group1** — `text` — The state.  
  _Example: `'Maharashtra'`_

- **group2** — `text` — The district.  
  _Example: `'Pune'`_

- **group3** — `text` — The city.  
  _Example: `'Pimpri'`_

- **image** — `text` — URL of the school’s logo or photo.  
  _Example: `'https://cdn.myapp.com/schools/st_mary_logo.png'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this school was added.  
  _Example: `'2025-07-02T10:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update timestamp.  
  _Example: `'2025-07-02T10:30:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag — `true` means hidden, not removed.  
  _Example: `false`_

- **firebase_id** — `text` — ID if synced with Firebase.  
  _Example: `'firebase_school_987654'`_

- **is_firebase** — `boolean` — Default: `false`  
  `true` if this record came from Firebase.  
  _Example: `false`_

- **udise** — `text` — Official UDISE code for the school.  
  _Example: `'27250400123'`_

- **group4** — `text` — The village name, if applicable.  
  _Example: `'Akurdi'`_

- **academic_year** — `text` — The current academic year for this school.  
  _Example: `'2025-2026'`_

- **language** — `text` — FK → [`public.language(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclanguage)  
  The main language of instruction for the school.  
  _Example: `'English'`_

- **student_login_type** — `USER-DEFINED` — How students log in.  
  _Example: `'phone_number'` or `'email'`_

- **is_ops** — `boolean` — Default: `false`  
  `true` if created by an operations user.  
  _Example: `true`_

- **program_id** — `uuid` — FK → [`public.program(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicprogram)  
  Program this school is linked to.  
  _Example: `'1111-2222-3333-444455556666'`_

- **model** — `USER-DEFINED` — Operational model type.  
  _Example: `'at_home'` or `'at_school'`_

- **address** — `text` — The full address of the school.  
  _Example: `'Plot 45, ABC Road, Pimpri, Pune - 411018'`_

- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  User ID of the operations person who created this record.  
  _Example: `'ops-9999-8888-7777-666655554444'`_

- **status** — `USER-DEFINED` — The status of the school whether the school is active, rejected or migrated.
  _Example: `'active'`,`'rejected'`,`'requested'`,`'migrated'`_

- **key_contacts** — `jsonb` — Contact details of the school requested user.  
  _Example: `'[{"name": "Ajax","phone": 9876543210}]'`_

- **whatsapp_bot_number** — `text` — Stores a whatsapp bot number for the school.  
  _Example: `'919876543210'`_

---

##  `public.school_course`
Links which courses are available for a given school.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique link ID.  
  _Example: `'uuid-1234-5678-90ab-cdef12345678'`_

- **school_id** — `uuid` — NOT NULL. FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool)  
  The school using this course.  
  _Example: `'school-uuid-1111-2222-3333-444455556666'`_

- **course_id** — `uuid` — NOT NULL. FK → [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse)  
  The course offered by this school.  
  _Example: `'course-uuid-7777-8888-9999-0000aaaabbbb'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this link was created.  
  _Example: `'2025-07-02T11:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T12:00:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag.  
  _Example: `false`_

- **is_firebase** — `boolean` — Default: `false`  
  True if synced from Firebase.  
  _Example: `false`_

- **is_ops** — `boolean` — Default: `false`  
  True if created by an operations user.  
  _Example: `true`_

- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The ops user who added this course link.  
  _Example: `'ops-user-uuid-9999-8888-7777-6666aaaa5555'`_


---

##  `public.school_data`
Stores detailed administrative and demographic data for schools, including UDISE linkage.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this school info record.  
  _Example: `'1234-5678-90ab-cdef12345678'`_

- **school_name** — `text`  
  The official name of the school which is mentioned in school table.  
  _Example: `'Govt. Primary School, Tibda'`_

- **district** — `text`  
  The district where the school is located.  
  _Example: `'Moradabad'`_

- **village** — `text`  
  The village or locality of the school.  
  _Example: `'Patti'`_

- **udise_code** — `text` — UNIQUE. The UDISE code that uniquely identifies the school in government data.  
  _Example: `'09120304501'`_

- **state** — `text`  
  The state where the school operates.  
  _Example: `'Uttar Pradesh'`_

- **block** — `text`  
  The block or sub-district region.  
  _Example: `'Bakharwa'`_

- **cluster** — `text`  
  Cluster name for administrative grouping.  
  _Example: `'Garhi Cluster'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this record was added.  
  _Example: `'2025-07-02T11:00:00Z'`_

- **updated_at** — `timestamp without time zone` — Default: `now()`  
  When this record was last updated.  
  _Example: `'2025-07-02T12:00:00'`_

- **instruction_medium** — `text`  
  Medium of instruction(s). May list multiple separated by commas.  
  _Example: `'ENGLISH, HINDI'`_

- **total_teachers** — `integer`  
  Total number of teachers at this school.  
  _Example: `12`_

- **pre_primary_section_available** — `boolean`  
  True if the school has a pre-primary section.  
  _Example: `true`_

- **school_type** — `text`  
  Type of school (e.g., `'Government'`, `'Private'`, `'Aided'`).  
  _Example: `'Government'`_

- **classes** — `text`  
  Class levels offered, may be range or comma-separated.  
  _Example: `'1-5'` or `'LKG, 1, 2, 3, 4, 5'`_

- **head_teachers** — `text`  
  Name(s) of head teachers, if multiple.  
  _Example: `'Mr. Ajay Kumar, Mrs. Neha Sharma'`_

- **head_teacher** — `text`  
  The main head teacher’s name.  
  _Example: `'Mr. Ajay Kumar'`_

- **country** — `text` — Default: `'India'`  
  The country.  
  _Example: `'India'`_

---

##  `public.school_user`
Links a user to a school with a specific role (like `principal`, `coordinator`).

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this link.  
  _Example: `'su-uuid-1234-5678-90ab-cdef98765432'`_

- **school_id** — `uuid` — NOT NULL. FK → [`public.school(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicschool)  
  The school the user is attached to.  
  _Example: `'school-uuid-abc1-2345-6789-defg12345678'`_

- **user_id** — `uuid` — NOT NULL. FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The user assigned to the school.  
  _Example: `'user-uuid-1111-2222-3333-444455556666'`_

- **role** — `USER-DEFINED` — NOT NULL. The user’s role.  
  _Example: `'principal'`, `'coordinator'`, `'sponser'`, `'field_coordinator'`_

  **`principal`** — Head of the school.  
  - Can create classes  
  - Can add courses to classes  
  - Can edit class-related details  

  **`coordinator`** — Supports the principal.  
  - Has the **same access as principal** (class creation, course management, and editing)  

  **`sponsor`** — External supporter (individual or organization).  
  - **View-only access** to school data and reports  
  - Cannot create or edit classes/courses  

  **`field_coordinator`** — Works across multiple schools.  
  - Has the **same access as principal**, but **restricted only to the schools they are assigned to**  


- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this user was linked to the school.  
  _Example: `'2025-07-02T11:30:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T12:30:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag.  
  _Example: `false`_

- **is_firebase** — `boolean` — Default: `false`  
  True if synced from Firebase.  
  _Example: `false`_

- **is_ops** — `boolean` — Default: `false`  
  True if created by an operations user.  
  _Example: `true`_

- **ops_created_by** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The ops user who added this record.  
  _Example: `'ops-user-uuid-abc1-2345-6789-defg98765432'`_


---

##  `public.special_users`
Defines system-level special users — e.g., super admins.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this special user record.  
  _Example: `'sp-uuid-1234-5678-90ab-cdef54321098'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this user got special status.  
  _Example: `'2025-07-02T12:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T12:30:00Z'`_

- **user_id** — `uuid` — FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)  
  The user who has this special status.  
  _Example: `'user-uuid-9999-8888-7777-666655554444'`_

- **is_deleted** — `boolean` — Flag for soft deletion.  
  _Example: `false`_

- **role** — `USER-DEFINED` — The special role name.  
  _Example: `'super_admin'`, `'operational_director'`_

  **`super_admin`** — System-level administrator with **full access** across all programs, schools, and users.  

  **`operational_director`** — Senior oversight role with **full access** across all programs, schools, and users.  


---

##  `public.sticker`
Stores collectible stickers for rewards/gamification.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique sticker ID.  
  _Example: `'st-uuid-1234-5678-90ab-cdefabcdef12'`_

- **name** — `character varying` — NOT NULL. Sticker name.  
  _Example: `'car'`_

- **image** — `text` — URL of the sticker’s image.  
  _Example: `'https://cdn.myapp.com/stickers/star_performer.png'`_

- **description** — `text` — Short description or how it’s earned.  
  _Example: `'Awarded to students who score above 90% in weekly quizzes.'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this sticker was created.  
  _Example: `'2025-07-02T12:15:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T12:45:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag.  
  _Example: `false`_


---

##  `public.subject`
Stores subjects.

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique subject ID.  
  _Example: `'sub-uuid-1234-5678-90ab-cdefabcd1234'`_

- **name** — `character varying` — NOT NULL. The name of the subject.  
  _Example: `'Maths', 'Hindi'`_

- **image** — `text` — URL of an icon or image for the subject.  
  _Example: `'https://cdn.myapp.com/subjects/maths_icon.png'`_

- **description** — `text` — Short description.  
  _Example: `'Covers numbers, algebra, geometry, and basic calculations.'`_

- **sort_index** — `integer` — Used for UI ordering.  
  _Example: `1`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When this subject was created.  
  _Example: `'2025-07-02T13:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T13:30:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag.  
  _Example: `false`_

---

##  `public.upload_queue`
Manages a queue for asynchronous processing of bulk data uploads in ops — useful for handling large, user batch creation, etc.

- **id** — `uuid` — **Primary Key**, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this upload job.  
  _Example: `'uploadqueue-uuid-1234-5678-90ab-cdef12345678'`_

- **uploading_user** — `uuid` — **FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)**  
  The user who initiated the upload request.  
  _Example: `'user-uuid-1111-2222-3333-444455556666'`_

- **start_time** — `timestamp with time zone`  
  The scheduled time for the system to start processing this upload.  
  _Example: `'2025-07-02T11:30:00Z'`_

- **payload** — `jsonb` — `NOT NULL`  
  The data being uploaded — stored as JSONB for flexible schema. Typically contains a bulk of rows.  
  _Example: `{ "students": [ {"name": "Ankit"}, {"name": "Ravi"} ] }`_

- **status** — `text` — Default: `'pending'`  
  The current status of this upload job. Common values: `'pending'`, `'processing'`, `'completed'`, `'failed'`.  
  _Example: `'processing'`_

- **error** — `text`  
  Stores any error message if the upload job fails.  
  _Example: `'File format not supported. Only CSV allowed.'`_

- **process_started_at** — `timestamp with time zone` — Default: `now()`  
  When the system actually started processing this upload.  
  _Example: `'2025-07-02T11:35:00Z'`_

- **batch_number** — `bigint`  
  An optional number to group related uploads (for example, multiple chunks of a huge dataset).  
  _Example: `20250702`_

- **is_locked** — `boolean` — Default: `false`  
  True if this job is locked by a worker to prevent parallel processing.  
  _Example: `true`_

- **locked_at** — `timestamp with time zone`  
  When this job was locked by a worker for exclusive processing.  
  _Example: `'2025-07-02T11:34:59Z'`_

- **locked_by** — `text`  
  Identifier for the worker or server node that locked this job.  
  _Example: `'worker-1'`_

---

##  `public.user`
The central table for storing all user profile information: students, teachers, parents, admins.

- **id** — `uuid` — **Primary Key**, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID for this user.  
  _Example: `'user-uuid-1234-5678-90ab-cdef12345678'`_

- **name** — `text`  
  Full name of the user.  
  _Example: `'Ankit Kumar'`_

- **email** — `text`  
  User’s email address.  
  _Example: `'ankit.kumar@example.com'`_

- **phone** — `text`  
  User’s phone number.  
  _Example: `'+91-9876543210'`_

- **gender** — `text`  
  Gender of the student.  
  _Example: `'Male'`_

- **image** — `text`  
  URL to the profile picture.  
  _Example: `'https://cdn.schoolapp.com/profiles/user123.jpg'`_

- **avatar** — `text`  
  user’s selected avatar.  
  _Example: `'owl'`_

- **language_id** — `uuid` — FK → [`public.language(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclanguage)
  Preferred language.  
  _Example: `'lang-uuid-aaaa-bbbb-cccc-ddddeeeeefff'`_

- **curriculum_id** — `uuid` — FK → [`public.curriculum(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccurriculum)
  Curriculum preference.  
  _Example: `'curriculum-uuid-1234'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When the user was created.  
  _Example: `'2025-07-02T12:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last updated timestamp.  
  _Example: `'2025-07-02T12:30:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete flag.  
  _Example: `false`_

- **is_tc_accepted** — `boolean` — Default: `false`  
  True if user accepted Terms & Conditions.  
  _Example: `true`_

- **age** — `integer`  
  Age of the student.  
  _Example: `4`_

- **grade_id** — `uuid` — FK → [`public.grade(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicgrade)
  Current grade of student.  
  _Example: `'grade-uuid-9999-8888'`_

- **music_off** — `boolean` — Default: `false`  
  True if user muted background music.  
  _Example: `true`_

- **sfx_off** — `boolean` — Default: `false`  
  True if user muted sound effects.  
  _Example: `false`_

- **fcm_token** — `text`  
  Firebase token for push notifications.  
  _Example: `'fcm:abc123xyz'`_

- **student_id** — `text`  
  Unique student ID.  
  _Example: `'SCH12345'`_

- **firebase_id** — `text`  
  Firebase Auth ID.  
  _Example: `'firebase-uid-abcdefg'`_

- **is_firebase** — `boolean` — Default: `false`  
  True if synced from Firebase.  
  _Example: `true`_

- **is_ops** — `boolean` — Default: `false`  
  True if this is an ops/admin account.  
  _Example: `true`_

- **stars** — `integer`  
  Total stars student earned.  
  _Example: `80`_

- **learning_path** — `text`  
  ID for assigned learning path.  
  _Example: `'"courses":{"courseList":[{"path_id":"87b1b637-9e2a-465e-b962-8e4b233e75ae","course_id":"63e40488-3c1a-47ab-aa8a-6f07ad21709f","subject_id":"54abf22e-7102-4e14-915b-acd8eab47d56","path":[{"lesson_id":"59cfd524-4a11-4246-a7aa-bbb37f068fd1","chapter_id":"6500f059-c866-446b-a669-ccc1a82225e6"},{"lesson_id":"9e4aa671-074a-4855-a064-640300855a5e",}]}'`_

- **ops_created_by** — `uuid` → [`public.user(id)`]  
  Admin user who created this record.  
  _Example: `'ops-user-uuid-5555'`_

- **reward** — `text`  
  JSON object containing reward information (e.g., last received reward and timestamp).  
  _Example:_  
  ```json
   {
    "reward_id": "262cc636-3618-4736-a7f6-dd253b990a5c",
    "timestamp": "2025-10-24T09:49:13.018Z"
   }


---

##  `public.user_badge`
Tracks which badges a user has earned.

- **user_id** — `uuid` — NOT NULL, FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)
  The user who owns the badge.  
  _Example: `'user-uuid-1234'`_

- **badge_id** — `uuid` — NOT NULL, FK → [`public.badge(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicbadge) 
  The badge awarded.  
  _Example: `'badge-uuid-9876'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When the badge was earned.  
  _Example: `'2025-07-02T13:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last updated.  
  _Example: `'2025-07-02T13:05:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete.  
  _Example: `false`_

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique row ID.  
  _Example: `'userbadge-uuid-5555'`_

- **is_seen** — `boolean`  
  True if user has seen the badge in app.  
  _Example: `true`_

- **is_firebase** — `boolean` — Default: `false`  
  Synced from Firebase?  
  _Example: `false`_



---

##  `public.user_bonus`
Tracks bonus lessons unlocked by the user on every month.

- **user_id** — `uuid` — NOT NULL, FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser) 
  User receiving the bonus.  
  _Example: `'user-uuid-1234'`_

- **bonus_id** — `uuid` — NOT NULL, FK → [`public.lesson(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiclesson) 
  Bonus lesson ID.  
  _Example: `'lesson-uuid-abc123'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When bonus was granted.  
  _Example: `'2025-07-02T13:10:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T13:15:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete.  
  _Example: `false`_

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID.  
  _Example: `'userbonus-uuid-3333'`_

- **is_seen** — `boolean`  
  True if user saw this bonus.  
  _Example: `true`_

- **is_firebase** — `boolean` — Default: `false`  
  Synced from Firebase?  
  _Example: `false`_



---

##  `public.user_course`
Links users to courses (enrollment).

- **user_id** — `uuid` — NOT NULL, FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)
  student enrolled.  
  _Example: `'user-uuid-5555'`_

- **course_id** — `uuid` — NOT NULL, FK → [`public.course(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publiccourse)
  Course enrolled for the students.  
  _Example: `'course-uuid-9999'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  Enrollment date.  
  _Example: `'2025-07-02T14:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T14:05:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete.  
  _Example: `false`_

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique ID.  
  _Example: `'usercourse-uuid-8888'`_

- **is_firebase** — `boolean` — Default: `false`  
  Synced from Firebase?  
  _Example: `false`_



---

##  `public.user_sticker`
Tracks stickers collected by a user.

- **user_id** — `uuid` — NOT NULL, FK → [`public.user(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicuser)
  Student who owns the sticker.  
  _Example: `'user-uuid-5555'`_

- **sticker_id** — `uuid` — NOT NULL, FK → [`public.sticker(id)`](https://github.com/chimple/cuba/wiki/DB-Schema#publicsticker)
  Sticker awarded.  
  _Example: `'sticker-uuid-7777'`_

- **created_at** — `timestamp with time zone` — NOT NULL, Default: `now()`  
  When the sticker was awarded.  
  _Example: `'2025-07-02T15:00:00Z'`_

- **updated_at** — `timestamp with time zone` — Default: `now()`  
  Last update.  
  _Example: `'2025-07-02T15:05:00Z'`_

- **is_deleted** — `boolean` — Default: `false`  
  Soft delete.  
  _Example: `false`_

- **id** — `uuid` — Primary Key, NOT NULL, Default: `gen_random_uuid()`  
  Unique row ID.  
  _Example: `'usersticker-uuid-1010'`_

- **is_seen** — `boolean`  
  True if user has seen the sticker.  
  _Example: `true`_

- **is_firebase** — `boolean` — Default: `false`  
  Synced from Firebase?  
  _Example: `false`_
