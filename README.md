<div align="center">

# وصل · Wasl

### Sales, inventory and after-sales service in one Arabic workspace

**Product design & full-stack development** · [Ahmed Almohamed](https://github.com/Ahmed-Almohamed)

[The workflow](#a-device-goes-in-for-repair) · [Mobile experience](#a-dashboard-built-for-phones) · [Engineering](#engineering-decisions) · [بالعربي](#عن-المشروع)

</div>

![Arabic dashboard showing sales, field operations and technical support](images/desktop.png)

## A device goes in for repair

A customer needs a replacement while their device is being serviced. A support agent ships the replacement, but the original device is still with the customer. **Which devices are still out, who has them, and where should each return go?**

I designed Wasl around questions like these. An agent can find the original order by customer phone number or SIM code, create a replacement request and record two tracking numbers. The outbound shipment reduces available stock. Receiving the original device puts it in maintenance. A status filter gives the team its follow-up list.

| Team | What they can do |
| --- | --- |
| Sales | Build a multi-item invoice, attach a SIM code and select a warehouse or technician’s stock. |
| Reviewers | Confirm a sale or cancel it with a reason. The original invoice stays available for review. |
| Field teams | Follow assigned installations, document work with photos and track repairs. |
| Support | Track replacements and returns, record shipping payments and handle renewals without shipping. |
| Managers | Assign roles per branch, review monthly outcomes and export filtered records. |

## A dashboard built for phones

<div align="center">
  <img src="images/mobile.png" width="40%" alt="Mobile dashboard with a bottom navigation bar, three workspaces and recent activity">
  &nbsp; &nbsp;
  <img src="images/reports.png" width="40%" alt="Monthly report with touch targets for confirmed, pending and cancelled sales">
</div>

The interface starts in Arabic, with right-to-left navigation, large touch targets and locally hosted fonts. A tap on a status takes the user to the matching records. I separated monthly sales from the detailed activity report so staff can answer a specific question without scrolling through a wide table.

## Engineering decisions

- **Multiple branches, one account.** Roles are assigned per branch. Server-side checks control which records, amounts and contact details each person can access.
- **Inventory that can be traced.** A cancellation returns previously issued quantities to their original location. Repeated confirmations are checked to prevent duplicate movements.
- **Two dates for every sale.** The business date drives reporting. A separate creation timestamp makes late entry visible.
- **Data migration.** I preserved source references, reconciled opening balances and checked imported records without replaying past stock movements.

**Stack** · JavaScript · HTML · CSS · Node.js · SQLite · Cloudflare Workers · D1

<div dir="rtl">

## عن المشروع

طوّرت «وصل» ليجمع المبيعات والمخزون والتشغيل الميداني والدعم الفني في تطبيق عربي واحد. صمّمت الواجهة للجوال والكمبيوتر، وبنيت إدارة الصلاحيات وقواعد البيانات ومسارات العمل والاختبارات، ونقلت السجلات من أنظمة سابقة مع التحقق من الأرصدة.

من شاشة واحدة يعرف الموظف أي جهاز انشحن للعميل وأي جهاز ما رجع بعد. ويقدر المدير يفتح تفاصيل أي حالة، يراجع سبب الإلغاء، ويتأكد من رجوع الكمية لنفس المستودع أو عهدة الفني.

</div>

---

This is a portfolio case study. Screenshots use fictional records from a local build. Source code, internal documentation, customer data and access to the deployed system are private.

**MADE BY [Sy0s](https://github.com/Ahmed-Almohamed) 💚**
