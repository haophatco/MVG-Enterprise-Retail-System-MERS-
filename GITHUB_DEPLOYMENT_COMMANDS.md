# GitHub Deployment Commands

Sau khi tạo repository trong GitHub, chạy trong thư mục `MVG-Enterprise-Retail-System`:

```powershell
git remote add origin https://github.com/<ORG_OR_USER>/MVG-Enterprise-Retail-System.git
git branch -M main
git push -u origin main
```

Khuyến nghị GitHub:

1. Bật branch protection cho `main`.
2. Yêu cầu pull request review trước khi merge.
3. Bật status check `Validate Markdown`.
4. Tạo labels: governance, sop, rds, ai, dashboard, master-data, pmo, risk.
5. Tạo milestones: Foundation, Store Development, RDS, Construction, Opening, AI-BI.
