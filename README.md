# script.ps0
Add-Type -AssemblyName System.Windows.Forms
Start-Sleep -Milliseconds 200
[System.Windows.Forms.SendKeys]::SendWait("{F11}")
Start-Sleep -Milliseconds 300

$skullBase = @"
          .                                                      .
        .n                   .                 .                  n.
  .   .dP                  dP                   9b                 9b.    .
 4    qXb         .       dX                     Xb       .        dXp     t
dX.    9Xb      .dXb    __                         __    dXb.     dXP     .Xd
9XXb._       _.dXXXXb dXXXXbo.                 .odXXXXb dXXXXb._       _.dXXP
 9XXXXXXXXXXXXXXXXXXXVXXXXXXXXOo.           .oOXXXXXXXXVXXXXXXXXXXXXXXXXXXXP
  `9XXXXXXXXXXXXXXXXXXXXX'~   ~`OOO8b   d8OOO'~   ~`XXXXXXXXXXXXXXXXXXXXXP'
    `9XXXXXXXXXXXP' `9XX'          `98v8P'           `XXP' `9XXXXXXXXXXXP'
        ~~~~~~~~      9X.          .db|db.          .XP      ~~~~~~~~
                      )b.  .dbo.dP'`v'`v'`9b.odb.  .d( 
                    ,dXXXXXXXXXXXb     ) (     dXXXXXXXXXXXb.
                   dXXXXXXXXXXXP'      `v'      `9XXXXXXXXXXXb
                  dXXXXXXXXXXXP                    9XXXXXXXXXXXb
                 dXXXXXXXXXXXXb                    dXXXXXXXXXXXXb
                 9XXb'   `XXXXXb                  dXXXXX'   `dXXP
                  `'       `XXXXb                dXXXX'       `'
                            `XXXXXb            dXXXXX'
                              `XXXXXb        dXXXXX'
                                `XXXXb.    .dXXXX'
                                  `XXXXXXXXXXX'
                                    `XXXXXXX'
"@

function Matrix {
    $line = -join ((33..126) | Get-Random -Count 110 | ForEach-Object {[char]$_})
    Write-Host $line -ForegroundColor Green
}

function Flash-Screen {
    $colors = @("Red","DarkRed","Black","Yellow","White")
    $Host.UI.RawUI.BackgroundColor = $colors | Get-Random
    $Host.UI.RawUI.ForegroundColor = $colors | Get-Random
}

function Glitch-Skull($skull) {
    $lines = $skull -split "`n"
    $shuffled = $lines | Sort-Object {Get-Random}
    foreach ($line in $shuffled) { Write-Host $line }
}

while ($true) {
    Flash-Screen
    Clear-Host
    Glitch-Skull $skullBase
    Write-Host "`n!!! ВНИМАНИЕ: ОБНАРУЖЕН ВИРУС RANTOX-Ω !!!" -ForegroundColor Red
    Write-Host "НЕУСТРАНИМОЕ ПОВРЕЖДЕНИЕ СИСТЕМЫ..." -ForegroundColor Red
    Write-Host ""

    for ($i = 1; $i -le 200; $i++) {
        $file = "C:\Windows\System32\core_$((Get-Random 100000 999999))\mod_$((Get-Random 100000 999999)).sys"
        Write-Host "☠ УДАЛЕНИЕ: $file" -ForegroundColor DarkRed
        Matrix

        if ((Get-Random -Minimum 1 -Maximum 12) -eq 6) {
            Write-Host "ОШИБКА: ядро системы не отвечает… восстановление невозможно…" -ForegroundColor Yellow
        }

        Flash-Screen
        if ((Get-Random -Minimum 1 -Maximum 3) -eq 2) { Glitch-Skull $skullBase }
        Start-Sleep -Milliseconds 20
    }
