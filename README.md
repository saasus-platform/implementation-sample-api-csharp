# Implementation Sample API - C#

This repository demonstrates the implementation of a SaaS application using the SaaSus SDK with **.NET Framework 4.8** and **.NET 8**.

See the documentation [API implementation using SaaS Platform](https://docs.saasus.io/ja/docs/implementation-guide/implementing-authentication-using-saasus-platform-apiserver)

## Table of Contents

1. [Steps for .NET Framework 4.8](#steps-for-net-framework-48)
2. [Steps for .NET 8](#steps-for-net-8)

## Steps for .NET Framework 4.8

### 1. Clone the Sample API Project

```bash
git clone https://github.com/saasus-platform/implementation-sample-api-csharp.git
```

### 2. Open the .NET Framework 4.8 project

Open `SampleWebAppDotNet48/SampleWebAppDotNet48.sln` in Visual Studio on Windows.

### 3. Restore NuGet packages

In Solution Explorer, right-click the solution and select **Restore NuGet Packages**.
Alternatively, run this from the repository root with `nuget.exe` available:

```powershell
nuget restore SampleWebAppDotNet48/SampleWebAppDotNet48.sln -Source https://api.nuget.org/v3/index.json
```

### 4. Update the SaaSus SDK from NuGet

In Visual Studio, open **Tools → NuGet Package Manager → Package Manager Console**.
Run the following command to update the SDK to the latest stable version from nuget.org.

```powershell
Update-Package saasus-sdk-csharp -ProjectName SampleWebAppDotNet48 -Source nuget.org
```

This command updates the local project references and `packages.config`.

### 5. Configure the Project in Visual Studio

1. **Open Visual Studio as an Administrator**  
   Ensure you open Visual Studio with administrative privileges to configure the application URL.

2. **Set the application URL**
   - Right-click the project in Solution Explorer and select **Properties**.
   - Go to the **Web** tab.
   - Set the **Project URL** to `http://localhost:80/`.

### 6. Configure the Environment

Edit the `Web.config` file in the `SampleWebAppDotNet48` directory to set the SaaSus API credentials. Add or modify the following entries:

```xml
<configuration>
  <appSettings>
    <add key="SAASUS_SECRET_KEY" value="xxxxxxxxxx" />
    <add key="SAASUS_API_KEY" value="xxxxxxxxxx" />
    <add key="SAASUS_SAAS_ID" value="xxxxxxxxxx" />
  </appSettings>
</configuration>
```

Replace `xxxxxxxxxx` with the values from the SaaSus Admin Console.

### 7. Setup the Database (PostgreSQL)

#### Option 1: Using Docker (Recommended)

Run the following command to start the database using Docker:

```sh
docker-compose up -d
```

#### Option 2: Install PostgreSQL Manually (For EC2 Windows, No Docker Support)

1. Download **PostgreSQL 13** from the official website:  
   [PostgreSQL Windows Download](https://www.postgresql.org/download/windows/)
2. Run the installer and follow the setup instructions:
   - **Superuser Username:** `postgres` (default, cannot be changed)
   - **Superuser Password:** `postgres` (recommended for local setup)
   - **Port:** `5432` (default, leave unchanged)
3. Open **SQL Shell (psql)**:
   - Press `Windows + S` and search for **SQL Shell (psql)**.
   - Click to open it.
   - Press **Enter** for all prompts until it asks for the password.
   - Enter the **Superuser Password** set during installation.
   - You should now see:
     ```
     postgres=#
     ```
4. Run `psql` and apply `init.sql` using the full path:
   - **For .NET Framework 4.8:**
     ```sql
     \i 'C:/path/to/implementation-sample-api-csharp/SampleWebAppDotNet48/init.sql'
     ```
   - **For .NET 8:**
     ```sql
     \i 'C:/path/to/implementation-sample-api-csharp/SampleWebAppDotNet8/init.sql'
     ```

### 8. Build and Run the Project

1. Open the project in Visual Studio.
2. Build the project in **Release** or **Debug** mode.
3. Run the application.

## Steps for .NET 8

### 1. Clone the Sample API Project

```bash
git clone https://github.com/saasus-platform/implementation-sample-api-csharp.git
cd implementation-sample-api-csharp/SampleWebAppDotNet8
```

### 2. Install the SaaSus SDK from NuGet

Add or update the SDK to the latest stable version from nuget.org, then restore
the project dependencies:

```bash
dotnet add SampleWebAppDotNet8.csproj package saasus-sdk-csharp
dotnet restore SampleWebAppDotNet8.csproj
```

The add command updates the SDK version in the local project file.

### 3. Configure the Environment

Edit the `appsettings.json` file in the `SampleWebAppDotNet8` directory to set the SaaSus API credentials. Modify it as follows:

```json
{
   "SaasusSettings": {
      "SAASUS_SECRET_KEY": "xxxxxxxxxx",
      "SAASUS_API_KEY": "xxxxxxxxxx",
      "SAASUS_SAAS_ID": "xxxxxxxxxx"
   }
}
```

Replace `xxxxxxxxxx` with the values from the SaaSus Admin Console.

### 4. Setup the Database (PostgreSQL)

Follow the same **Windows installation steps** as in the .NET Framework 4.8 section, ensuring you apply the correct `init.sql` for the respective application.

### 5. Build and Run the Project

1. Build the project:

   ```bash
   dotnet build
   ```

2. Run the project:

   ```bash
   dotnet run
   ```
