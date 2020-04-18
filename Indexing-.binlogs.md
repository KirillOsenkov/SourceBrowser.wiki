# Indexing MSBuild .binlog files

An MSBuild .binlog is a detailed binary log of everything that happened during the build. See here for more information: https://msbuildlog.com

A new feature in SourceBrowser is indexing binlogs:

Here's the primary commit
https://github.com/KirillOsenkov/SourceBrowser/commit/b79ff9c

Instead of passing an .sln file to HtmlGenerator, you can now pass a .binlog file instead. Instead of loading the solution into MSBuildWorkspace and running a design-time build for each project to populate the Roslyn workspace, it parses the binlog for all Csc task invocations, reads the command line arguments and populates the Roslyn workspace from those.

As a huge benefit of this approach, MSBuild isn't used by indexing at all. All the information we need is extracted from the .binlog after a given repo builds, all we need is the original source files used during the build in their original locations, and the binlog. So no SDK resolution, none of that stuff. And we get absolutely correct contents, exactly what the compiler saw, guaranteed by construction.

Instead of passing an .sln to HtmlGenerator, pass the binlog from the solution build. Everything else should remain the same. This approach is more likely to work for highly customized build where the classic SourceBrowser didn't work because of MSBuildWorkspace limitations.

This feature is first introduced in NuGet 1.0.27: https://www.nuget.org/packages/SourceBrowser/1.0.27