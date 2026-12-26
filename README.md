# HR System

ASP.NET Core MVC application for internal HR operations: employees, departments, attendance, official holidays, pay settings, and monthly salary reports.

The UI is branded Pioneer Solutions. There is no login or ASP.NET Identity; routes are not protected by authentication.

## Features

- **Employees** — list and filter by name or department; create, edit, and delete employee records (profile, department, contract dates, default attendance hours, salary).
- **Departments** — list, add, edit, and delete departments.
- **Attendance** — list reports with filters for employee name, department, and date range; create, edit, and delete daily check-in/check-out rows. Excel files (`.xls` / `.xlsx`) can be uploaded and bulk-inserted into the attendance table.
- **Salary report** — choose an employee, month, and year. The report uses attendance rows, the employee’s scheduled hours, general pay settings (extra-hour and discount-hour rates), and official holidays. A details page shows a printable summary.
- **General settings** — store extra-hour rate, discount-hour rate, and two weekly off-days. The app keeps a single settings row.
- **Official holidays** — add, edit, and delete named holiday dates used when counting working days for the salary report.
- **Dashboard** — home page is a static admin template; it does not load live totals from the database.

Remote validation endpoints check national ID, dates, times, salary, and phone values on the employee and attendance forms.

## Tech stack

- .NET 5 / ASP.NET Core MVC
- Entity Framework Core 5 with SQL Server
- Repository classes registered in `Startup`
- Razor views, Tag Helpers, Bootstrap, jQuery, and jQuery Unobtrusive Validation
- Excel import via OLE DB (`System.Data.OleDb`) and `SqlBulkCopy`

`EPPlus` and `NPOI` are referenced in the project file; the live import path uses OLE DB.

## Project structure

```
HR-System/
├── README.md
└── HRSystem/
    ├── HRSystem.sln
    └── HRSystem/
        ├── Program.cs
        ├── Startup.cs
        ├── appsettings.json          # ConnectionStrings:LocalCS
        ├── Controllers/              # Home, Employee, Department, AttentanceReport,
        │                             # SalaryReport, GeneralSetting, OfficialHolidays, Error
        ├── Models/                   # Employee, Department, AttendanceReport,
        │                             # GeneralSetting, OfficialHolidays, HRSystemContext
        ├── Services/                 # Repository interfaces and implementations
        ├── CustomValidation/         # Metadata validation attributes
        ├── Migrations/
        ├── Views/
        └── wwwroot/                  # CSS/JS, admin theme assets, Uploads/
```

The solution and web project live under `HRSystem/HRSystem/`. Attendance URLs and types use the spelling `Attentance` as in the code.

## How to run

**Prerequisites**

- [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0)
- SQL Server
- EF Core tools (`dotnet tool install --global dotnet-ef`) if you apply migrations from the CLI
- For Excel import: Windows with an OLE DB provider that can read `.xlsx` (the import path is Windows-oriented)

**Database**

1. Update the connection string `LocalCS` in `HRSystem/HRSystem/appsettings.json` if you are not using a local SQL Server instance with Windows authentication. The default is:

   ```
   Data Source=.;Initial Catalog=HrSystem;Integrated Security=True
   ```

2. The same connection string is also hard-coded in `HRSystemContext.OnConfiguring` and in the Excel import action. Keep those in sync with `appsettings.json` if you change the server or database name.

3. Apply the schema:

   ```bash
   cd HRSystem/HRSystem
   dotnet ef database update
   ```

   There is no seed data. Create departments, optional general settings, holidays, and employees from the UI.

**Run**

```bash
cd HRSystem/HRSystem
dotnet run
```

Open [http://localhost:5000](http://localhost:5000).

Suggested order in the UI: departments → general settings → official holidays → employees → attendance (manual or Excel) → salary report.
