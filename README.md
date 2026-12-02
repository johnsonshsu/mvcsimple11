# mvcsimple11

ASP.NET Core MVC（C#）簡易版 `dotnet new` 範本，目標框架為 **.NET 11.0**。

- 範本名稱：ASP.NET Core MVC C# 簡易版 .net11.0
- 簡短名稱（shortName）：`mvcsimple11`
- 識別碼（identity）：`mvc.simple.11.Template`

## 需求

- [.NET 11 SDK](https://dotnet.microsoft.com/download)

## 安裝範本

在本資料夾執行：

```powershell
dotnet new install .
```

確認已安裝：

```powershell
dotnet new list mvcsimple11
```

## 使用範本建立專案

```powershell
dotnet new mvcsimple11 -n MyApp
```

建立時，檔名、命名空間與內容中所有的 `mvcsimple11` 都會被替換成 `MyApp`。

## 解除安裝範本

```powershell
dotnet new uninstall <本資料夾的絕對路徑>
```

## 開發與執行

```powershell
dotnet build mvcsimple11.csproj
dotnet run --project mvcsimple11.csproj
dotnet watch run --project mvcsimple11.csproj   # 熱重載
dotnet publish mvcsimple11.csproj
```

預設網址：

| 設定檔 | 網址 |
| ------ | ---- |
| http | http://localhost:5062 |
| https | https://localhost:7074、http://localhost:5062 |

在 VS Code 中，也可使用 [.vscode/tasks.json](.vscode/tasks.json) 內的 `build`、`publish`、`watch` 工作。

## 專案內容

```
Controllers/   HomeController
Models/        ErrorViewModel
Views/         Home（Index、Privacy）、Shared（_Layout、Error 等）
wwwroot/       site.css、site.js，以及 lib/ 下的 bootstrap、jquery、jquery-validation
Program.cs     minimal hosting 設定
```

重點說明：

- 使用 `AddControllersWithViews()`，預設路由為 `{controller=Home}/{action=Index}/{id?}`。
- 靜態資源使用 `MapStaticAssets()` 搭配 `.WithStaticAssets()`。
- 非 Development 環境會啟用 `UseExceptionHandler("/Home/Error")` 與 HSTS。
- 前端函式庫已直接放在 `wwwroot/lib`，不需額外安裝。
- `mvcsimple11.csproj` 啟用 `Nullable`，但刻意在 `NoWarn` 中抑制多數 nullable 與部分分析器警告。
- 已啟用 `GenerateDocumentationFile` 與 OpenAPI 文件產生（輸出至專案根目錄）。
