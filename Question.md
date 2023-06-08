<img width="239" alt="Screen Shot 2023-06-08 at 12 08 04 AM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/052c424d-13cb-4dd5-b3db-777e6d424440">

Question Entity:
- QuestionID: Primary Key (Auto-generated)
- QuestionContent: String (actual question)
- InterviewId: Foreign Key (Which interview question belongs to)
- UserGenerated: boolean (Whether the question was created by a user or not)
- CreateDate: DateTime (When question was created)

Note: all properties are nullable