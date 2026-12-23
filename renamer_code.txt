$folder = "$env:USERPROFILE\Downloads"
$log = "$env:USERPROFILE\rename-log.csv"
$files = @(Get-ChildItem -LiteralPath $folder -Recurse -File -Filter "MP3Now.com_YouTube_Media_*")

foreach ($file in $files) {
    $name = $file.BaseName -replace '^MP3Now\.com_YouTube_Media_[A-Za-z0-9_-]{11}_', '' -replace '_\d+_vbr(?=( \(\d+\))?$)', ''
    $new = Rename-Item -LiteralPath $file.FullName -NewName ($name + $file.Extension) -PassThru
    if ($new) { [pscustomobject]@{Old = $file.Name; New = $new.FullName} | Export-Csv -LiteralPath $log -Append -NoTypeInformation -Encoding UTF8 }
}
