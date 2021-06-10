# Welcome to the Database Operations Wiki!

This library is being provided to use deployment/utilities to automate some of the operations that can be performed on a MS SQL Server Database.

## Introduction

When I have had to back up and restore databases, I used the tools in MS SQL Server Management Studio or Azure Data Studio.  For most of the work I do, this is perfectly fine.

The problem came when I had to create a tool used in C# to do this process for me.  Now the process is quite easy using a small SQL script.  However, when I went looking for a library on NuGet for me to use, there were none.

So I had to write my own.