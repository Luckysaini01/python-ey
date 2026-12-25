# ASCII Video Player

Yeh Python project ek video ko ASCII characters (`.`, `:`, `+`, `#`, `@` jaise symbols) se draw karke animated player window mein dikhata hai. Video ke bright aur dark areas alag characters mein convert hote hain. Start mein ek particle swirl animation video ke first frame ko banati hai.

## Browser / live version

`index.html` browser mein chalne wala version hai. GitHub Pages enable hone ke baad ise yahan khola ja sakta hai: <https://luckysaini01.github.io/python-ey/>. Browser version mein **Play**, **Pause**, **Restart**, **Fullscreen**, aur **Detail** controls hain. Yeh same `ascii-player/eye2.mp4` video use karta hai.

## Project files

- `ascii-player/video_to_ascii.py` — video process karne aur ASCII player chalane wala Python script.
- `ascii-player/eye2.mp4` — default input video. Script isi file ko load karta hai.

## Requirements

- Python 3
- Python packages: OpenCV, NumPy, aur Pygame

Project folder (`python-ey`) mein PowerShell kholkar packages install karo:

```powershell
python -m pip install opencv-python numpy pygame
```

Agar project ke root mein `.venv` virtual environment use kar rahe ho, pehle activate karo:

```powershell
.\.venv\Scripts\Activate.ps1
```

Uske baad upar wala install command chalao.

## Player kaise run karein

PowerShell mein `ascii-player` folder par jao aur script chalao:

```powershell
cd .\ascii-player
python video_to_ascii.py
```

`eye2.mp4` ko `video_to_ascii.py` ke saath isi folder mein rehna chahiye, kyunki script uska relative path use karta hai. Player fullscreen mein khulta hai. Agar `python` command kaam na kare, Windows par `py video_to_ascii.py` try karo.

## Controls

| Key | Kaam |
| --- | --- |
| `Space` | Video pause ya resume |
| `F` | Fullscreen on/off toggle |
| `R` | Swirl intro animation dobara chalao |
| `Esc` ya `Q` | Player band karo |

## Apna video use karna

Apni video file ko `ascii-player` folder mein rakho. `video_to_ascii.py` ke top par `VIDEO_PATH` setting ko us file ke naam se update karo, jaise:

```python
VIDEO_PATH = "my_video.mp4"
```

Video file readable format mein honi chahiye. Agar video load na ho, filename aur folder check karo; OpenCV ko video format decode karna bhi aana chahiye.

## Display settings

Script ke top par in settings ko badal kar output customize kar sakte ho:

- `COLS` — ASCII characters mein width. Zyada value se detail badhti hai aur rendering heavy ho sakti hai.
- `FONT_SIZE` — characters ka size.
- `FG_COLOR` aur `BG_COLOR` — text aur background colors (RGB values).
- `FULLSCREEN` — `True` se fullscreen start; `False` se windowed mode.
- `INTRO_ENABLED` — swirl intro enable/disable.
- `SWIRL_SECONDS`, `MORPH_SECONDS` — intro ke swirl aur video mein settle hone ka duration.

## Kaise kaam karta hai

1. OpenCV video ke frames read karta hai aur grayscale mein convert karta hai.
2. Har frame ko configured character width tak resize kiya jata hai; font ke proportions ke hisaab se row count nikala jata hai.
3. Brightness ko ASCII character set ke symbols se map karke frames taiyar hote hain.
4. Pygame symbols ko screen par draw karta hai aur video ke FPS ke hisaab se frames chalata hai.
5. Intro ke dauran first frame ke non-space characters particles ki tarah ghoomkar apni final positions par aate hain.

## Troubleshooting

- **`No module named ...`** — project environment activate karke dependencies install karo.
- **Video open nahi hota** — `VIDEO_PATH` aur file ka exact naam check karo; default setup mein `eye2.mp4` `ascii-player` folder mein hona chahiye.
- **Window turant band ho jaye** — PowerShell se command chalao, taaki error message dikh sake.
- **Rendering slow ho** — `COLS` ko kam karo; kam columns ka matlab kam ASCII characters draw karne honge.
