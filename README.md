# Customizing the Blazor Kanban Edit Dialog Using Templates

A small Blazor sample demonstrating how to customize the edit dialog for the [Blazor Kanban](https://www.syncfusion.com/gantt-sdk/blazor-kanban-board) component with templates. The project includes dialog templates and example code for creating, reading, updating, and deleting cards using the Kanban dialog UI.

## Overview

This sample shows how to replace the default edit dialog with a custom template to control the layout and inputs users use to edit card data. It also demonstrates integrating dialog-based editing with the Kanban CRUD workflow.

## Features

- **Custom edit dialog templates** - Demonstrates how to customize the default Kanban edit dialog using Blazor templates.
- **Personalized editing experience** - Creates a tailored interface for editing card details based on application requirements.
- **Custom form layouts** - Organizes editing fields with flexible layouts to improve usability and data entry.
- **Template-based dialog customization** - Replaces the default dialog content with fully customized UI elements.
- **Rich editor controls** - Integrates Syncfusion input components such as TextBox, DropDownList, DatePicker, and other form controls within the edit dialog.
- **Dynamic data binding** - Binds form controls directly to Kanban card data for seamless editing and updates.
- **Improved user experience** - Displays relevant information in a structured format to simplify task management workflows.
- **Validation support** - Enables input validation within the customized edit dialog to maintain data integrity.
- **Syncfusion Kanban integration** - Showcases edit dialog customization capabilities available in the Syncfusion Blazor Kanban component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`CustomKanbanEditDialog.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `CustomKanbanEditDialog.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

**Documentation**: https://help.syncfusion.com/gantt-sdk/blazor/kanban/dialog

**Online example**: https://blazor.syncfusion.com/demos/kanban/dialog-editing?theme=fluent2

## Troubleshooting & support

If you encounter issues, confirm that packages are restored, the project builds, and the license key is registered correctly. For more details about Syncfusion components consult the Syncfusion Blazor documentation.
