# Java Training Environment Setup Files

Portable Java/web development setup files for training (plus AnyDesk for remote support). This repo contains zipped folders from `D:\project\softwares` (excluding `TortoiseGit` and installers).

## What's included

| Zip | What it is | Notes |
|---|---|---|
| `zips/jdk-21.0.13.1+2.zip` | JDK 21 (portable) | Set `JAVA_HOME` and add to `PATH` |
| `zips/apache-maven-3.9.16.zip` | Maven 3.9.16 (portable) | Needs `JAVA_HOME` |
| `zips/apache-tomcat-11.0.29.zip` | Tomcat 11.0.29 (portable) | Needs `JAVA_HOME` |
| `zips/eclipse.zip` | Eclipse IDE folder | May need to re-point JDK/Tomcat/workspace on a new machine |
| `zips/PortableGit.zip` | Portable Git | Add `cmd` folder to `PATH` |
| `zips/Python314.zip` | Python 3.14 (portable folder) | Run `python.exe` directly / add to `PATH` |
| `zips/mysql-db.zip` | Portable MySQL 8.0.40 + scripts | Clean package (no `data/`); requires init + path updates (see below) |
| `zips/AnyDesk.zip` | AnyDesk remote desktop (portable) | Run `AnyDesk.exe`; no installation required |

> Not included: `TortoiseGit` (requires installer/shell-extension registration) and `_installers/`.

## General install steps (Windows)

1. Create a folder on the target machine, for example:
   ```cmd
   mkdir D:\project\softwares
   ```
   (You can use a different location, but MySQL files contain hardcoded `D:\project\softwares\mysql-db` paths that must be updated if you do.)
2. Download the zip(s) you need from the `zips/` folder and extract them into `D:\project\softwares\`.
   - Example result: `D:\project\softwares\jdk-21.0.13.1+2\...`, `D:\project\softwares\apache-tomcat-11.0.29\...`, etc.
3. Set environment variables (System/User) as needed:

   **JDK**
   - `JAVA_HOME` = `D:\project\softwares\jdk-21.0.13.1+2`
   - Add to `PATH`: `%JAVA_HOME%\bin`
   - Verify:
     ```cmd
     java -version
     javac -version
     ```

   **Maven** (needs JDK)
   - (Optional) `MAVEN_HOME` = `D:\project\softwares\apache-maven-3.9.16`
   - Add to `PATH`: `D:\project\softwares\apache-maven-3.9.16\bin`
   - Verify:
     ```cmd
     mvn -version
     ```

   **Tomcat 11** (needs JDK)
   - (Optional) `CATALINA_HOME` = `D:\project\softwares\apache-tomcat-11.0.29`
   - Start:
     ```cmd
     D:\project\softwares\apache-tomcat-11.0.29\bin\startup.bat
     ```
   - Stop:
     ```cmd
     D:\project\softwares\apache-tomcat-11.0.29\bin\shutdown.bat
     ```
   - Open: http://localhost:8080

   **Portable Git**
   - Add to `PATH`: `D:\project\softwares\PortableGit\cmd`
   - Verify:
     ```cmd
     git --version
     ```

   **Python 3.14**
   - Add to `PATH`: `D:\project\softwares\Python314`
   - (Optional) also add: `D:\project\softwares\Python314\Scripts`
   - Verify:
     ```cmd
     python --version
     ```

   **Eclipse**
   - Run: `D:\project\softwares\eclipse\eclipse.exe`
   - On a new machine, reconfigure if prompted:
     - Workspace location
     - Installed JRE (`JAVA_HOME` / JDK 21)
     - Tomcat runtime (`apache-tomcat-11.0.29`)

   **AnyDesk (remote support)**
   - Run: `D:\project\softwares\AnyDesk\AnyDesk.exe`
   - Portable - no installation required.

## MySQL portable setup (`mysql-db.zip`)

`mysql-db.zip` contains MySQL 8.0.40 (`mysql-8.0.40-winx64`) plus helper scripts and a preconfigured `my.ini`.
For portability, this zip **excludes** the original `data/`, `logs/`, `tmp/`, `uploads/` folders and `mysql.pid` (you will initialize a fresh data directory).

### Important (before starting)
- Recommended extract location: `D:\project\softwares\mysql-db` (matches existing config).
- If you extract to a different location, update hardcoded paths in `D:\project\softwares\mysql-db\my.ini`:
  - `basedir`, `datadir`, `log-error`, `pid-file`, `tmpdir`, `secure-file-priv`
- `setup-db.ps1` contains a hardcoded SQL path (`D:\project\sourceCode\JavaWebProgramsICT\Topic3_JSP_Servlet_Examples\database.sql`). Update that path if your project is in a different location.
- Run MySQL initialization/start scripts on the target machine (do not reuse a `data/` folder copied from another machine unless you know it is compatible and MySQL was stopped cleanly).

### First-time setup (PowerShell)
```powershell
cd D:\project\softwares\mysql-db
powershell -ExecutionPolicy Bypass -File .\init-mysql.ps1
powershell -ExecutionPolicy Bypass -File .\start-mysql.ps1
powershell -ExecutionPolicy Bypass -File .\setup-db.ps1     # optional: loads Topic3 sample DB (fix SQL path first if needed)
```

### Daily use
```powershell
powershell -ExecutionPolicy Bypass -File .\start-mysql.ps1
powershell -ExecutionPolicy Bypass -File .\stop-mysql.ps1
```

### MySQL command line (after adding to PATH)
Add to `PATH`: `D:\project\softwares\mysql-db\mysql-8.0.40-winx64\bin`

Then:
```cmd
mysql -u root -p
```

### Default DB config (Topic3 training app)
- Host: `localhost`
- Port: `3306`
- Database: `ict_jsp_servlet`
- User: `root`
- Password: `root` (as configured by the included setup scripts)
- JDBC URL: `jdbc:mysql://localhost:3306/ict_jsp_servlet?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC`

## Notes / prerequisites
- These are Windows x64 portable folders (no MSI install for most tools).
- A target machine may need the **Microsoft Visual C++ Redistributable** for MySQL/Python.
- Eclipse/Tomcat/Maven may still require local path reconfiguration on a different machine.
- TortoiseGit is intentionally not included because it needs a proper Windows installer to register shell extensions.
