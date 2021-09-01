## Overview
The ScriptScripter.Command executable is used to apply database scripts in batch/service mode, without a UI.  If run in a UI environment you'll see the typical Console screen with out the output shown, otherwise it will just run silently and never wait for user interaction.

## Example use
### Trusted/Windows Authentication
ScriptScripter.Command.exe **-s** (local) **-d** MyDb **-f** "C:\Temp\MyScripts.xml" **-t**

### User and Password
_ScriptScripter.Command.exe_ **-s** (local) **-d** MyDb **-f** "C:\Temp\MyScripts.xml"**-u** MyUser **-p** "i love passwords"

### Hint
Use -v for verbose, which will write out to the log the exact Sql being applied for each script

### Apology
Currently the -f (ScriptFilePath) does not support relative paths, you must include the full path

## Output/Log
Use the NLog.config file to control where the log file should be written (if it all)

The default location is set to write to:
_${specialfolder:folder=CommonApplicationData}\ScriptScripter.Command\app-logs.${shortdate}.txt_ which means by default you'll find the files in windows->run->_%programdata%\ScriptScripter.Command_

For more details on logging targets view the NLog config file Wiki
https://github.com/nlog/nlog/wiki/Configuration-file

## Command Line Parameters
  **-f, --scriptfilepath**       _Required_
The full path to the script file that is to be applied

  **-s, --server**        _Required_
The server name (with instance) to connect to

  **-d, --databasename**         _Required_
The database to apply the scripts to

  **-t, --trustedconnection**    _Optional_
When specified, connect to the database using Windows Authentication

  **-u, --user**                 _Optional_
User for the database connection use when not using Trusted Connection

  **-p, --password**             _Optional_
Password for the database connection use when not using Trusted Connection

  **-v, --verbose**              _Optional_
Set output to verbose messages.

  **--help**                     
Display this help screen.

  **--version**                  
Display version information.

## Why can't I use a connectionString?
Under the hood, ScriptScripter uses SQL Server SMO for applying the scripts (which allows you to use GO and all the other syntax you are used to using with SSMS), but SMO doesn't use a connection string.  Instead, you must individually specify the servername, the databasname and the user/pass or TrustedConnection.
### Couldn't ScriptScripter parse the Connect String to get those?
Probably yes, but it would be misleading because there are a ton of features in a connections string that would _not_ be supported, causing frustration if you tried to use them.