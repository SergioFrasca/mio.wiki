$utf8 = [System.Text.UTF8Encoding]::new($false, $true)

$files = @(Get-ChildItem -Path . -Recurse -Filter "*.java" -File |
    Where-Object {
        $_.FullName -notmatch '\\(target|build|\.git)\\'
    } |
    Where-Object {
        try {
            $bytes = [System.IO.File]::ReadAllBytes($_.FullName)
            $null = $utf8.GetString($bytes)
            $false
        }
        catch [System.Text.DecoderFallbackException] {
            $true
        }
    })

Write-Host "File da convertire: $($files.Count)"