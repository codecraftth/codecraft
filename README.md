# CODECRAFT — ห้องเรียนเขียนโค้ด

เว็บเรียนรู้การเขียนโปรแกรม C, Python, C++, C# และ Java พร้อมแบบฝึกและแบบประเมิน

เว็บไซต์ static อยู่ที่ root ของ repository นี้ และเผยแพร่ด้วย GitHub Pages:

**https://codecraftth.github.io/codecraft/**

## การ deploy

Workflow `.github/workflows/deploy.yml` deploy เว็บไซต์เมื่อมีการ push ไปที่
branch `main` หรือเมื่อสั่งรันเองที่ **Actions → Deploy CODECRAFT → Run workflow**

ใน Settings → Pages ให้เลือก **GitHub Actions** เป็น build and deployment source

## รันในเครื่อง

```bash
python3 -m http.server 8000
```

จากนั้นเปิด http://localhost:8000/
