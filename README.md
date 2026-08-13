PowerShell 7.4 minimal cli version (LTS)

Base: .NET 8.0.25

Key improvements:

Added the common parameter -ProgressAction to control progress display behavior.

The experimental feature PSNativeCommandPreserveBytePipe is now a stable feature – byte streams are now preserved when piping to native commands.

Improved handling of empty strings – now throws ArgumentException instead of ArgumentNullException.

Test-Json now uses JsonSchema.NET (Draft 4 support has been removed).

Removed unused PSv2 code, including the TabExpansion function.

The Windows MSI package now allows you to disable telemetry during installation.

Enhanced Test-Connection – more detailed information for TCP tests.
