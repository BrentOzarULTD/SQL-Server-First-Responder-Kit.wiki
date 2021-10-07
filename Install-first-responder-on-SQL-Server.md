<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>How to install first responder on RDS / SQL Server</title>
</head>
<body>
<h3>How to install first responder on RDS / SQL Server</h3>
<p>The fist responder kit does not require a repository, but you do have the option to create one. While I was installing first responder, I kept wishing the instructions were in one place. I kept finding instructions in various videos and in some of the code and decided to put them in a markdown doc for my own sanity. Then I found this wiki and decided to copy my work here and hope it makes a difference for the next new guy.</p>

<p>AWS will not allow you to install code into the master database. I chose to install Hallergren and first responder into the DBATools database and run the code from this database. Thank you Brent for making these tools and for all the videos on youtube. You are making one hell of a difference for me and my continued career as a DBA.</p>

<p>Henry Wycislo - Houston, Texas. October 2021</p>

