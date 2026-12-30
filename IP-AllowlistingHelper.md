# Allowing IP Address(s) when all IP Addresses are Blocked.

If using remote address & blocking, you can use this helper to defind a list of publicRanges with your ip's carved out.


```powershell
function ConvertTo-UInt32([string]$ip) {
    $b = [Net.IPAddress]::Parse($ip).GetAddressBytes(); [Array]::Reverse($b); [BitConverter]::ToUInt32($b, 0)
}
function ConvertTo-IPv4([uint32]$n) {
    $b = [BitConverter]::GetBytes($n); [Array]::Reverse($b); ([Net.IPAddress]::new($b)).ToString()
}

# Turns "a.b.c.d/n", "a.b.c.d-e.f.g.h" or "a.b.c.d" into a numeric range; returns $null for non-IPv4 (e.g. IPv6)
function ConvertTo-IPv4Range([string]$item) {
    $item = $item.Trim()
    if ($item -match '^(\d+\.\d+\.\d+\.\d+)/(\d{1,2})$') {
        $prefix = [int]$Matches[2]
        if ($prefix -gt 32) { throw "Invalid prefix length: $item" }
        $size  = [int64]1 -shl (32 - $prefix)
        $base  = [int64](ConvertTo-UInt32 $Matches[1])
        $start = $base - ($base % $size)                     # normalize to network address
        return [pscustomobject]@{ Start = $start; End = $start + $size - 1 }
    }
    if ($item -match '^(\d+\.\d+\.\d+\.\d+)-(\d+\.\d+\.\d+\.\d+)$') {
        $s = [int64](ConvertTo-UInt32 $Matches[1]); $e = [int64](ConvertTo-UInt32 $Matches[2])
        if ($s -gt $e) { throw "Range start is after end: $item" }
        return [pscustomobject]@{ Start = $s; End = $e }
    }
    if ($item -match '^\d+\.\d+\.\d+\.\d+$') {
        $n = [int64](ConvertTo-UInt32 $item)
        return [pscustomobject]@{ Start = $n; End = $n }
    }
    return $null
}

# Splits a numeric range into the fewest CIDR blocks
function ConvertTo-Cidr([int64]$start, [int64]$end) {
    while ($start -le $end) {
        $size = [int64]1
        while ($size -lt 4294967296 -and ($start % ($size * 2)) -eq 0 -and ($start + $size * 2 - 1) -le $end) {
            $size *= 2
        }
        "$(ConvertTo-IPv4 $start)/$(32 - [int][math]::Round([math]::Log($size, 2)))"
        $start += $size
    }
}

function Remove-IpFromRanges {
    param(
        [Parameter(Mandatory)][string[]]$Ranges,
        [Parameter(Mandatory)][string[]]$Exclude,
        [switch]$AsCidr
    )
    $ex = foreach ($x in $Exclude) {
        $r = ConvertTo-IPv4Range $x
        if ($r) { $r } else { Write-Warning "Skipping non-IPv4 exclusion '$x' (IPv6 not supported)" }
    }
    $ex = $ex | Sort-Object Start

    foreach ($item in $Ranges) {
        $r = ConvertTo-IPv4Range $item
        if (-not $r) { $item; continue }                     # pass IPv6 entries through unchanged

        $cur = $r.Start
        $pieces = foreach ($x in $ex) {
            if ($x.End -lt $cur -or $x.Start -gt $r.End) { continue }
            if ($x.Start -gt $cur) { [pscustomobject]@{ Start = $cur; End = $x.Start - 1 } }
            $cur = [math]::Max($cur, $x.End + 1)
            if ($cur -gt $r.End) { break }
        }
        if ($cur -le $r.End) { $pieces = @($pieces) + [pscustomobject]@{ Start = $cur; End = $r.End } }

        foreach ($p in $pieces) {
            if ($AsCidr) { ConvertTo-Cidr $p.Start $p.End }
            else         { "$(ConvertTo-IPv4 $p.Start)-$(ConvertTo-IPv4 $p.End)" }
        }
    }
}
```

## Example:

```powershell
$publicRanges = @(
    "1.0.0.0-9.255.255.255","11.0.0.0-100.63.255.255","100.128.0.0-126.255.255.255",
    "128.0.0.0-169.253.255.255","169.255.0.0-172.15.255.255","172.32.0.0-192.167.255.255",
    "192.169.0.0-223.255.255.255","2000::/3"
)

## Mix of CIDR blocks, a range and a single IP
$vpnGateways = @("203.0.113.0/28", "198.51.100.20-198.51.100.25", "192.0.2.10")   # <VERIFY_THIS> your real gateway IPs

$blockRanges = Remove-IpFromRanges -Ranges $publicRanges -Exclude $vpnGateways
$blockRanges

# Same result as CIDR blocks
Remove-IpFromRanges -Ranges $publicRanges -Exclude $vpnGateways -AsCidr
```

- CIDR input is normalized. If you pass a host address with a prefix, e.g. 203.0.113.5/28, it's treated as the whole 203.0.113.0/28 network. If you meant a single IP, pass 203.0.113.5 or /32.
- Exclusions can overlap or touch. They're sorted and handled in order, so overlaps don't create gaps or duplicates.
- Use range output for Intune. One start-end range per row keeps the list short. -AsCidr can produce many more entries, because a range like 192.169.0.0-203.0.112.255 doesn't align to CIDR boundaries and splits into a dozen or more blocks. It's useful if another tool only accepts CIDR.
- IPv6 exclusions aren't supported. They're skipped with a warning, and 2000::/3 passes through unchanged. If your gateways have IPv6 addresses, those still need to be split by hand.
