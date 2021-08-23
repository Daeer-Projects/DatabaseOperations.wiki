# Welcome to the Database Operations Wiki!

The purpose of this library is to provide the consumer with tools to perform database operations.  The library has been designed for use in deployment/utilities to automate the tasks usually done manually.

**NOTE:** <br/>
Microsoft SQL Server Databases only.

## Introduction

I have used tools in Microsoft SQL Server Management Studio or Azure Data Studio to back up databases.  The programs provided me with the tools needed to conduct the tasks required.

The problem came when I had to create a tool used in C# to do the same process for me. Now the process is easy using a small SQL script. However, when I went looking for a library on NuGet for me to use, there were none.

So, I made this library that I am now putting out there for other people to use.

## Supported Versions

The two SQL commands used in this library are supported since SQL Server 2005.

Recommendation is to restrict the use of this library to SQL Server 2012 and later.