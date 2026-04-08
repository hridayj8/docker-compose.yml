# docker-compose.yml
drone
# -----------------------------------------------------------------
# 1️⃣ Allow the script to run for this session only (no permanent policy change)
# -----------------------------------------------------------------
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass

# -----------------------------------------------------------------
# 2️⃣ Run the script (copy‑paste the whole block)
# -----------------------------------------------------------------
$ErrorActionPreference = 'Stop'   # makes any error abort the script instantly

# -------------------------------------------------------------
# ***** EDIT THIS LINE ONLY – your GitHub user name *****
# -------------------------------------------------------------
$GitHubUser = "hridayj8"   # <‑‑ ← put your GitHub username here, nothing else

# -------------------------------------------------------------
# Helper functions
# -------------------------------------------------------------
function Log($msg)   { Write-Host "[INFO] $msg" -ForegroundColor Cyan }
function Warn($msg)  { Write-Host "[WARN] $msg" -ForegroundColor Yellow }
function Fatal($msg) { Write-Host "[ERROR] $msg" -ForegroundColor Red; exit 1 }

# -------------------------------------------------------------
# 0️⃣ Check Docker daemon
# -------------------------------------------------------------
Log "Checking Docker daemon..."
try { docker version | Out-Null } catch { Fatal "Docker is NOT running. Start Docker Desktop and try again." }
Log "Docker is running."

# -------------------------------------------------------------
# 1️⃣ Create a working folder on the Desktop
# -------------------------------------------------------------
$Desktop = [Environment]::GetFolderPath('Desktop')
$WorkDir = Join-Path $Desktop "DroneDesigner"

if (Test-Path $WorkDir) {
    Warn "Folder $WorkDir already exists – removing it first."
    Remove-Item -Recurse -Force $WorkDir
}
New-Item -ItemType Directory -Path $WorkDir | Out-Null
Set-Location $WorkDir

# -------------------------------------------------------------
# 2️⃣ Clone the repository (source only)
# -------------------------------------------------------------
$RepoUrl = "https://github.com/$GitHubUser/drone-designer.git"
Log "Cloning repository from $RepoUrl ..."
git clone $RepoUrl .    # clone **into the current folder**
if ($LASTEXITCODE -ne 0) { Fatal "Git clone failed. Verify that the repo exists and is public." }

# -------------------------------------------------------------
# 3️⃣ Build the Docker images (first run can be 2‑5 min)
# -------------------------------------------------------------
Log "Building Docker images (this may take several minutes)…"
docker compose build
if ($LASTEXITCODE -ne 0) { Fatal "docker compose build failed." }

# -------------------------------------------------------------
# 4️⃣ Start the stack (detached)
# -------------------------------------------------------------
Log "Starting the stack (docker compose up -d)…"
docker compose up -d
if ($LASTEXITCODE -ne 0) { Fatal "docker compose up failed." }

# -------------------------------------------------------------
# 5️⃣ Give containers a moment and open the UI
# -------------------------------------------------------------
Start-Sleep -Seconds 5
$URL = "http://localhost:8501"
Log "Opening the UI → $URL"
Start-Process $URL

# -------------------------------------------------------------
# 6️⃣ Final reminder
# -------------------------------------------------------------
Write-Host ""
Write-Host "✅  Drone‑Designer is now running!" -ForegroundColor Green
Write-Host "   • UI:        $URL"
Write-Host "   • Backend:   http://localhost:8000/docs"
Write-Host ""
Write-Host "When you are finished, stop everything with:" -ForegroundColor Cyan
Write-Host "   docker compose down" -ForegroundColor Yellow
Write-Host ""
Write-Host "You can delete the folder $WorkDir anytime to reclaim space."

