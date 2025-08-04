# Relational Schema Based on ERD

## 1. EMP (Employee)
EMP(SSN, Fname, Lname, BirthDate, Gender, DepartmentNumber, SuperSSN)  
- PK: SSN  
- FK: DepartmentNumber → Dept(Dnum)  
- FK: SuperSSN → EMP(SSN)  

## 2. Dept (Department)
Dept(Dnum, Dname, Location, ManagerSSN, HireDate)  
- PK: Dnum  
- FK: ManagerSSN → EMP(SSN)  

## 3. Project
Project(Pnum, Pname, Location, City, Dnum)  
- PK: Pnum  
- FK: Dnum → Dept(Dnum)  

## 4. Work
Work(SSN, Pnum, Hours)  
- PK: (SSN, Pnum)  
- FK: SSN → EMP(SSN)  
- FK: Pnum → Project(Pnum)  

## 5. Dependent
Dependent(SSN, DependentName, BirthDate, Gender)  
- PK: (SSN, DependentName)  
- FK: SSN → EMP(SSN)

