
<p align="left">
  <img src="https://github.com/RRUZ/vcl-styles-plugins/blob/master/InnoSetup%20plugin/Images%20Site/output_qkrcra.gif" alt="Mix" title="Sample of Inno Setup Styled"/>
</p>

# Introduction #

VCL Styles for Inno Setup is a Free and Open Source plugin (dll) that allows you to add skins to the installers created by  <a href='http://www.jrsoftware.org/isinfo.php'>Inno setup</a>.

# Features #

**The plugin supports all the Inno controls**

  * TNewEdit
  * TPasswordEdit
  * TNewMemo
  * TNewComboBox
  * TNewListBox
  * TNewButton
  * TNewCheckBox
  * TNewRadioButton
  * TSelectFolderForm
  * TFolderTreeView
  * TStartMenuFolderTreeView
  * TRichEditViewer
  * TNewStaticText
  * TNewNotebook
  * TNewNotebookPage

**Support for ANSI and Unicode versions of Inno setup.**

**Support for menus.**

**Support for shell dialogs (open/save file, select folder).**

**Includes 30+ VCL Styles (skins), a set of wizard images and samples inno scripts.**

![https://theroadtodelphi.files.wordpress.com/2014/12/output_1n5chq.gif](https://theroadtodelphi.files.wordpress.com/2014/12/output_1n5chq.gif)

The current size of the plugin is about 1.6 mb, but when is included (and compressed) in the script only add ~500 Kb to the final installer.


# Screenshots #

![https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_39_10-setup-my-program.png](https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_39_10-setup-my-program.png)

![https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_30_10-greenshot.png](https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_30_10-greenshot.png)

![https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_23_45-setup-my-program.png](https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_23_45-setup-my-program.png)

![https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_20_50-browse-for-folder.png](https://theroadtodelphi.files.wordpress.com/2014/12/2014-12-06-05_20_50-browse-for-folder.png)

![https://theroadtodelphi.files.wordpress.com/2014/12/opendialog.png](https://theroadtodelphi.files.wordpress.com/2014/12/opendialog.png)

# How to use it #

In order to use the plugin you must follow these steps

  1. Add the VclStylesinno.dll file to your inno setup script and the VCL Style file (skin) to use.
  1. Import the function _LoadVCLStyleW_ for Unicode versions of Inno setup or the _LoadVCLStyleA_ method for the Ansi version
  1. Import the function UnLoadVCLStyles
  1. In the InitializeSetup function extract the style to use and call the _LoadVCLStyle_ method passing the name of the style file
  1. Finally in the DeinitializeSetup function call the _UnLoadVCLStyles_ method.

Note : To avoid a delay in the startup of the setup list the VclStylesinno.dll and the skin file at the top of the **Files** section.

This is documented in the [Inno Setup Help](http://www.jrsoftware.org/ishelp/index.php?topic=scriptdll).

_...If you use a 'files:' prefix and solid compression is enabled, be sure to list your DLLs at (or near) the top of the **Files** section. In order to extract an arbitrary file in a solid-compressed installation, Setup must first decompress all prior files (to a temporary buffer in memory). This can result in a substantial delay if a number of other files are listed above the specified file in the **Files** section._


## Installer Sample script ##

```delphi
[Files]
Source: ..\VclStylesinno.dll; DestDir: {app}; Flags: dontcopy
Source: ..\Styles\Amakrits.vsf; DestDir: {app}; Flags: dontcopy
 
[Code]
// Import the LoadVCLStyle function from VclStylesInno.DLL
procedure LoadVCLStyle(VClStyleFile: String); external 'LoadVCLStyleW@files:VclStylesInno.dll stdcall';
// Import the UnLoadVCLStyles function from VclStylesInno.DLL
procedure UnLoadVCLStyles; external 'UnLoadVCLStyles@files:VclStylesInno.dll stdcall';
 
function InitializeSetup(): Boolean;
begin
  ExtractTemporaryFile('Amakrits.vsf');
  LoadVCLStyle(ExpandConstant('{tmp}\Amakrits.vsf'));
  Result := True;
end;
 
procedure DeinitializeSetup();
begin
  UnLoadVCLStyles;
end;

```

## Uninstaller sample script ##

```delphi
#define VCLStylesSkinPath "{localappdata}\VCLStylesSkin"
[Files]
Source: ..\VclStylesinno.dll; DestDir: {#VCLStylesSkinPath}; Flags: uninsneveruninstall
Source: ..\Styles\Amakrits.vsf; DestDir: {#VCLStylesSkinPath}; Flags: uninsneveruninstall


[Code]
// Import the LoadVCLStyle function from VclStylesInno.DLL
procedure LoadVCLStyle(VClStyleFile: String); external 'LoadVCLStyleW@files:VclStylesInno.dll stdcall setuponly';
procedure LoadVCLStyle_UnInstall(VClStyleFile: String); external 'LoadVCLStyleW@{#VCLStylesSkinPath}\VclStylesInno.dll stdcall uninstallonly';
// Import the UnLoadVCLStyles function from VclStylesInno.DLL
procedure UnLoadVCLStyles; external 'UnLoadVCLStyles@files:VclStylesInno.dll stdcall setuponly';
procedure UnLoadVCLStyles_UnInstall; external 'UnLoadVCLStyles@{#VCLStylesSkinPath}\VclStylesInno.dll stdcall uninstallonly';

function InitializeSetup(): Boolean;
begin
 ExtractTemporaryFile('Amakrits.vsf');
 LoadVCLStyle(ExpandConstant('{tmp}\Amakrits.vsf'));
 Result := True;
end;

procedure DeinitializeSetup();
begin
	UnLoadVCLStyles;
end;

function InitializeUninstall: Boolean;
begin
  Result := True;
  LoadVCLStyle_UnInstall(ExpandConstant('{#VCLStylesSkinPath}\Amakrits.vsf'));
end;

procedure DeinitializeUninstall();
begin
  UnLoadVCLStyles_UnInstall;
end;
```

# Downloads #

* <a href='http://goo.gl/Exkewk'>Installer regular version</a>. 
* <a href='https://dl.dropboxusercontent.com/u/12733424/Blog/VCL%20Styles%20InnoSetup/SetupVCLStylesInno_Lite.exe'>Installer lite version</a>. 


The current version of the plugin is 1.5.4.0 release Date 20151029