$sourceEncoding = [System.Text.Encoding]::GetEncoding("ISO-8859-1")
$targetEncoding = [System.Text.UTF8Encoding]::new($false)

foreach ($file in $files) {
    $bytes = [System.IO.File]::ReadAllBytes($file.FullName)
    $content = $sourceEncoding.GetString($bytes)

    [System.IO.File]::WriteAllText(
        $file.FullName,
        $content,
        $targetEncoding
    )
}

Write-Host "Convertiti $($files.Count) file."