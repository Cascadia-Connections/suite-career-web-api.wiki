<img width="198" alt="Screen Shot 2023-06-08 at 12 07 50 AM" src="https://github.com/Cascadia-Connections/suite-career-web-api/assets/102691814/d9263c83-fa80-4547-8305-ab36a9efcbaa">


Session Entity:  
- SessionId: Primary Key (auto-generated)
- StartDate: DateTime (when user starts session)
- UserId: Foreign Key (user who starts session)
- InterviewId: Foreign Key (interview being practiced in session)
- EndDate: DateTime (when user ends session)