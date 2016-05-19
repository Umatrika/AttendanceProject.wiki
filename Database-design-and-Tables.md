Database Tables Used:  

1. **Attendance Table**  
  
    TABLE [dbo].[Attendance]  
    [Attendance_ID] INT          IDENTITY (1, 1) NOT NULL,  
    [Instructor_ID] INT          NOT NULL,  
    [Student_ID]    INT          NOT NULL,  
    [Subject_ID]    INT          NOT NULL,  
    [Hours]         INT          NOT NULL,  
    [AttendanceDT]  DATETIME     CONSTRAINT [DF_Attendance_AttendanceDT] DEFAULT (getdate()) NULL,  
    [Active]        NVARCHAR (1) CONSTRAINT [DF_Attendance_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Attendance_Attendance_ID] PRIMARY KEY CLUSTERED ([Attendance_ID] ASC)  

2. **Instructor Table**  
  
    TABLE [dbo].[Instructor]  
    [Instructor_ID] INT           IDENTITY (1, 1) NOT NULL,  
    [FirstName]     NVARCHAR (20) NOT NULL,  
    [LastName]      NVARCHAR (20) NOT NULL,  
    [Email]         NVARCHAR (50) NOT NULL,  
    [Password]      NVARCHAR (10) NOT NULL,  
    [Active]        NVARCHAR (1)  CONSTRAINT [DF_Instructor_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Instructor_Email] PRIMARY KEY CLUSTERED ([Email] ASC)  

3. **Student Table**  
  
    TABLE [dbo].[Student]  
    [Student_ID]   INT            IDENTITY (1, 1) NOT NULL,  
    [FirstName]    NVARCHAR (20)  NOT NULL,  
    [LastName]     NVARCHAR (20)  NOT NULL,  
    [Email]        NVARCHAR (50)  NOT NULL,  
    [DOB]          DATETIME       NULL,  
    [MobileNumber] NVARCHAR (12)  NULL,  
    [Adrress]      NVARCHAR (20)  NULL,  
    [City]         NVARCHAR (20)  NULL,  
    [State]        NVARCHAR (2)   NULL,  
    [Zip]          NVARCHAR (15)  NULL,  
    [Notes]        NVARCHAR (200) NULL,  
    [Active]       NVARCHAR (1)   CONSTRAINT [DF_Student_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Student_Student_ID] PRIMARY KEY CLUSTERED ([Email] ASC)  

4. **Subject Table**  
  
   TABLE [dbo].[Subject]  
    [Subject_ID]    INT            IDENTITY (1, 1) NOT NULL,  
    [SubjectName]   NVARCHAR (20)  NOT NULL,  
    [DepatmentID]   INT            NULL,  
    [DepatmentName] NVARCHAR (20)  NOT NULL,  
    [Description]   NVARCHAR (200) NULL,  
    [Active]        NVARCHAR (1)   CONSTRAINT [DF_Subject_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Subject_Subject_ID] PRIMARY KEY CLUSTERED ([Subject_ID] ASC)  
  
5. **Subject Instructor Table**  
  
    TABLE [dbo].[Subject_Instructor]  
    [Subject_ID]    INT          NOT NULL,  
    [Instructor_ID] INT          NOT NULL,  
    [RegisterDT]    DATETIME     CONSTRAINT [DF_Subject_Instructor_RegisterDT] DEFAULT (getdate()) NOT NULL,  
    [Active]        NVARCHAR (1) CONSTRAINT [DF_Subject_Instructor_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Subject_Instructor] PRIMARY KEY CLUSTERED ([Subject_ID] ASC, [Instructor_ID] ASC)  
  
6. **Subject Student Table**  
  
    TABLE [dbo].[Subject_Student]  
    [Subject_ID] INT          NOT NULL,  
    [Student_ID] INT          NOT NULL,  
    [RegisterDT] DATETIME     CONSTRAINT [DF_Subject_Student_RegisterDT] DEFAULT (getdate()) NULL,  
    [Active]     NVARCHAR (1) CONSTRAINT [DF_Subject_Student_Active] DEFAULT ('Y') NOT NULL,  
    CONSTRAINT [PK_Subject_Student] PRIMARY KEY CLUSTERED ([Subject_ID] ASC, [Student_ID] ASC)  
 