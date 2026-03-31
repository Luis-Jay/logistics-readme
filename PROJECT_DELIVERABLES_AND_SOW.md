# PROJECT DELIVERABLES AND SCOPE OF WORK

## SPX Logistics Business Monitoring System

**Project Reference:** LBMS-SPX-2026  
**Document Version:** 1.0  
**Date:** March 31, 2026  
**Status:** For MOA Agreement

---

## 1. EXECUTIVE SUMMARY

This document outlines the scope of work, deliverables, timeline, and responsibilities for the development and implementation of a comprehensive Logistics Business Monitoring System for SPX delivery operations. The system will provide end-to-end tracking of staff payroll, daily deliveries, remittances, expenses, and automated reporting capabilities across multiple hubs.

---

## 2. PROJECT OBJECTIVES

### 2.1 Primary Objectives
- Automate staff attendance tracking and payroll calculations
- Streamline delivery monitoring and remittance verification
- Provide real-time visibility into operational expenses
- Enable data-driven decision-making through comprehensive dashboards
- Generate automated daily, weekly, and monthly reports
- Improve cash flow management and financial accountability

### 2.2 Expected Outcomes
- 80% reduction in manual data entry and calculation errors
- Real-time visibility into business performance metrics
- Automated payroll processing reducing processing time by 90%
- Complete audit trail for all financial transactions
- Improved remittance compliance and tracking

---

## 3. SCOPE OF WORK

### 3.1 IN SCOPE

#### Phase 1: Foundation & Data Capture (Weeks 1-2)
**1. User Management System**
- Multi-role authentication (Admin, Hub Manager, Rider)
- Role-based access control (RBAC)
- User profile management
- Secure login/logout functionality

**2. Staff Management Module**
- Staff registry (Riders, Drivers, Backroom, Hub Managers)
- Employment type classification (Full-time, Per-delivery)
- Hub assignment tracking
- Rate configuration (base salary, per-delivery rates)
- Staff status management (Active/Inactive)

**3. Attendance Tracking System**
- Daily attendance recording for full-time employees
- Attendance history and reports
- Attendance summary by staff and date range
- Automated attendance-based salary calculations

**4. Cash Advance Management**
- Cash advance recording and tracking
- Staff-wise advance history
- Weekly deduction automation
- Outstanding balance tracking

**5. Penalty Management System**
- Lost parcel penalty recording
- Reason and documentation tracking
- Automatic payroll deductions
- Penalty history and audit trail

**6. Delivery Management Module**
- FMS file upload functionality (Admin)
- Delivery assignment to riders
- Daily delivery quantity tracking
- Area/zone coverage recording
- Delivery history and analytics
- Bulk upload capability from SPX FMS

**7. Inbound Parcel Tracking**
- Daily inbound parcel entry (Hub Manager)
- Hub-wise inbound tracking
- Date-wise inbound history
- Inbound vs delivered reconciliation

**8. Unsuccessful Parcel Module**
- Failed delivery recording
- Reason categorization
- Rider accountability tracking
- Retry scheduling capability

**9. Remittance Management System**
- Rider remittance submission portal
- Proof of remittance upload (receipt/screenshot)
- Reference number tracking
- Date and time stamp recording
- Remittance verification workflow
- Missing remittance alerts
- Short remittance detection

**10. Expense Management Module**
- Multi-category expense recording:
  - Payroll expenses
  - Bills (Electric, Water, Internet, Hub Rental)
  - Maintenance and Operating Expenses (MOOE)
  - Other operational expenses
- Receipt upload and storage
- Hub-wise expense allocation
- Approval workflow
- Expense history and reporting

#### Phase 2: Database & Backend Infrastructure (Weeks 2-3)
**11. Database Architecture**
- Supabase PostgreSQL database setup
- Data models for:
  - Users and authentication
  - Hubs and locations
  - Staff and employment details
  - Attendance records
  - Cash advances
  - Penalties
  - Inbound parcels
  - Delivered parcels
  - Unsuccessful parcels
  - Remittances
  - Expenses
- Database security and access policies
- Row-level security (RLS) implementation
- Automated backups and recovery procedures

**12. Data Validation & Integrity**
- Input validation rules
- Data consistency checks
- Duplicate prevention mechanisms
- Referential integrity enforcement

**13. File Storage System**
- Secure file upload system
- Receipt and proof storage
- File organization by category and date
- Access control for sensitive documents

#### Phase 3: Automation & Calculations (Weeks 3-4)
**14. Automated Payroll Calculation Engine**
- Weekly payroll computation:
  - Full-time staff: (Base Salary / Days in Month) × Days Worked
  - Riders: Number of Deliveries × Rate per Delivery
  - Automatic deductions: Cash Advances + Penalties
  - Net pay calculation
- Payroll history and audit trail
- Payroll summary reports by period

**15. Financial Analytics Engine**
- Revenue calculation:
  - Expected income based on deliveries
  - Actual remittances tracking
  - Variance analysis
- Expense aggregation by category and hub
- Profit/Loss computation
- Cash flow analysis

**16. Alert System**
- Missing remittance detection
- Short remittance alerts
- Unusual expense flagging
- Low cash flow warnings
- Payroll processing reminders

**17. Expected vs Actual Reconciliation**
- Expected remittance calculation per rider
- Actual vs expected comparison
- Discrepancy reporting
- Variance tracking over time

#### Phase 4: Dashboard & Reporting (Weeks 4-5)
**18. Admin Dashboard**
- Key Performance Indicators (KPIs):
  - Total revenue (weekly/monthly)
  - Total expenses by category
  - Profit/Loss metrics
  - Total deliveries
  - Total remittances
  - Missing remittances count
  - Cash flow status
- Visual analytics:
  - Revenue vs Expenses charts
  - Profit/Loss trend lines
  - Expense breakdown (pie/bar charts)
  - Delivery performance graphs
  - Hub-wise performance comparison
- Real-time data updates
- Date range filtering

**19. Hub Manager Dashboard**
- Hub-specific metrics
- Daily inbound parcel summary
- Delivery performance by rider
- Operational notes and alerts

**20. Rider Dashboard**
- Personal delivery history
- Remittance submission portal
- Earnings summary
- Outstanding advances and penalties

**21. Reporting System**
- **End-of-Day (EOD) Reports:**
  - Total inbound parcels per hub
  - Deliveries by rider with quantities
  - Areas covered
  - Unsuccessful deliveries with reasons
  - Remittances submitted with proof
  - Daily expenses
  - Report generation timestamp
  - Generated by (user audit)

- **Weekly Reports:**
  - Weekly payroll summary
  - Total deliveries and remittances
  - Expense breakdown by category
  - Revenue vs expense analysis
  - Profit/Loss statement
  - Missing remittance summary
  - Week-over-week comparison

- **Monthly Reports:**
  - Monthly financial summary
  - Total income and expenses
  - Net profit/loss
  - Hub-wise performance
  - Staff performance metrics
  - Expense trends
  - Cash flow statement

- **Export Capabilities:**
  - PDF export for all reports
  - Excel export with formatted data
  - CSV export for accounting integration
  - Print-friendly formatting

**22. Analytics & Insights**
- Rider performance ranking
- Hub efficiency metrics
- Expense pattern analysis
- Revenue forecasting indicators
- Cost per delivery analysis

#### Phase 5: Testing & Deployment (Week 6)
**23. Quality Assurance**
- Comprehensive testing:
  - Unit testing for calculations
  - Integration testing for workflows
  - User acceptance testing (UAT)
  - Cross-browser compatibility testing
  - Mobile responsiveness testing
  - Performance and load testing
  - Security testing

**24. Data Migration**
- Historical data import (if applicable)
- Data validation and cleanup
- Test data setup for training

**25. Deployment**
- Production environment setup
- Domain configuration
- SSL certificate installation
- Production database setup
- Backup automation
- Monitoring setup

**26. Training & Documentation**
- User manuals:
  - Admin user guide
  - Hub Manager user guide
  - Rider user guide
- Video tutorials for key features
- System administration guide
- Troubleshooting guide
- Training sessions:
  - 2-hour admin training session
  - 1-hour hub manager training session
  - 30-minute rider training session

#### Phase 6: Support & Handover (Week 7)
**27. Go-Live Support**
- 2 weeks of intensive support post-launch
- Bug fixing and immediate issue resolution
- User support via email/chat
- Performance monitoring

**28. Knowledge Transfer**
- System architecture documentation
- Codebase documentation
- Database schema documentation
- Deployment procedures
- Backup and recovery procedures

### 3.2 OUT OF SCOPE

The following items are explicitly excluded from this project scope:

1. **Third-Party Integrations:**
   - Direct integration with SPX FMS system (manual file upload instead)
   - Integration with external accounting software (export functionality provided)
   - SMS or email notification system (in-app alerts only)
   - Payment gateway integration

2. **Hardware:**
   - Physical devices (computers, tablets, phones)
   - Networking equipment
   - Receipt scanners or printers

3. **Additional Modules:**
   - Customer relationship management (CRM)
   - Inventory management beyond parcels
   - Vehicle tracking/GPS integration
   - Automated scheduling system
   - HR management features (leave, benefits, etc.)

4. **Advanced Features:**
   - AI/ML-based forecasting
   - Mobile native applications (responsive web app provided)
   - Blockchain-based audit trail
   - Advanced business intelligence tools

5. **Content:**
   - Historical data entry (system starts fresh or Client provides clean data)
   - Policy and procedure documentation
   - Legal compliance documentation

---

## 4. DELIVERABLES

### 4.1 Software Deliverables

| # | Deliverable | Description | Format | Delivery Date |
|---|-------------|-------------|--------|---------------|
| 1 | Source Code | Complete application source code with version control | GitHub Repository | Week 6 |
| 2 | Database Schema | Complete database structure with documentation | SQL Scripts + Documentation | Week 6 |
| 3 | Deployed Application | Live, production-ready web application | Web URL (HTTPS) | Week 6 |
| 4 | Admin Panel | Fully functional administrative interface | Web Interface | Week 6 |
| 5 | Hub Manager Portal | Hub operations management interface | Web Interface | Week 6 |
| 6 | Rider Portal | Rider remittance submission interface | Web Interface | Week 6 |

### 4.2 Documentation Deliverables

| # | Deliverable | Description | Format | Delivery Date |
|---|-------------|-------------|--------|---------------|
| 7 | User Manual - Admin | Comprehensive admin user guide | PDF | Week 7 |
| 8 | User Manual - Hub Manager | Hub manager operational guide | PDF | Week 7 |
| 9 | User Manual - Rider | Rider portal usage guide | PDF | Week 7 |
| 10 | Technical Documentation | System architecture and API docs | PDF + Markdown | Week 7 |
| 11 | Database Documentation | Schema diagrams and data dictionary | PDF | Week 7 |
| 12 | Deployment Guide | Server setup and deployment procedures | PDF + Markdown | Week 7 |
| 13 | Training Materials | Video tutorials and quick reference guides | Video (MP4) + PDF | Week 7 |

### 4.3 Report Templates

| # | Deliverable | Description | Export Formats | Delivery Date |
|---|-------------|-------------|----------------|---------------|
| 14 | EOD Report Template | End-of-day operational report | PDF, Excel | Week 5 |
| 15 | Weekly Report Template | Weekly business summary | PDF, Excel | Week 5 |
| 16 | Monthly Report Template | Monthly financial statement | PDF, Excel | Week 5 |
| 17 | Payroll Report Template | Staff payroll computation report | PDF, Excel | Week 5 |
| 18 | Expense Report Template | Detailed expense breakdown | PDF, Excel | Week 5 |

### 4.4 Training Deliverables

| # | Deliverable | Description | Duration | Delivery Date |
|---|-------------|-------------|----------|---------------|
| 19 | Admin Training Session | Live training for administrators | 2 hours | Week 7 |
| 20 | Hub Manager Training | Live training for hub managers | 1 hour | Week 7 |
| 21 | Rider Training | Live training for riders | 30 minutes | Week 7 |
| 22 | Recorded Training Videos | Video library for future reference | 6-8 videos | Week 7 |

---

## 5. PROJECT TIMELINE

### 5.1 Detailed Timeline

| Phase | Week | Activities | Milestones | Deliverables |
|-------|------|------------|------------|--------------|
| **Phase 1: Foundation** | 1-2 | • User authentication<br>• Staff management<br>• Attendance tracking<br>• Delivery tracking<br>• Remittance portal<br>• Expense management | ✓ Data capture modules complete<br>✓ All input forms functional<br>✓ File upload working | Working prototypes of all input modules |
| **Phase 2: Backend** | 2-3 | • Database setup<br>• Data models<br>• Security policies<br>• File storage<br>• API development | ✓ Database fully configured<br>✓ All data models implemented<br>✓ Security enabled | Complete database with sample data |
| **Phase 3: Automation** | 3-4 | • Payroll calculations<br>• Financial analytics<br>• Alert system<br>• Reconciliation engine | ✓ All calculations automated<br>✓ Alerts functioning<br>✓ Payroll processing complete | Automated calculation engine |
| **Phase 4: Dashboard** | 4-5 | • Admin dashboard<br>• Role-specific views<br>• Charts and KPIs<br>• Report generation<br>• Export functionality | ✓ All dashboards complete<br>✓ Reports generating<br>✓ Export working | Fully functional reporting system |
| **Phase 5: Testing** | 6 | • Unit testing<br>• Integration testing<br>• UAT<br>• Bug fixes<br>• Deployment | ✓ All tests passed<br>✓ UAT approved<br>✓ Production deployed | Live production system |
| **Phase 6: Launch** | 7 | • Training sessions<br>• Documentation<br>• Go-live support<br>• Knowledge transfer | ✓ Training completed<br>✓ Documentation delivered<br>✓ System live | Operational system with trained users |

### 5.2 Project Milestones

| Milestone | Target Date | Acceptance Criteria |
|-----------|-------------|---------------------|
| Project Kickoff | Week 1, Day 1 | MOA signed, project initiated |
| Data Capture Modules Complete | Week 2, End | All input forms functional and tested |
| Database & Backend Complete | Week 3, End | All data operations working |
| Automation Engine Complete | Week 4, End | Payroll and calculations automated |
| Dashboard & Reports Complete | Week 5, End | All reports generating correctly |
| UAT Passed | Week 6, Day 3 | Client approval on all features |
| Production Deployment | Week 6, Day 5 | System live and accessible |
| Training Complete | Week 7, Day 3 | All users trained |
| Project Handover | Week 7, Day 5 | Documentation delivered, support begins |

---

## 6. ROLES AND RESPONSIBILITIES

### 6.1 Development Team Responsibilities

**Developer/Implementation Team will:**
- Design and develop all system modules as specified
- Implement database architecture and security
- Create automated calculation engines
- Develop dashboards and reporting features
- Conduct thorough testing before deployment
- Deploy the system to production environment
- Provide training and documentation
- Offer go-live support for 2 weeks post-launch
- Fix any bugs discovered during warranty period

### 6.2 Client Responsibilities

**Client (SPX Logistics Business Owner) will:**
- Provide clear requirements and business rules
- Designate a primary point of contact for the project
- Provide timely feedback on deliverables (within 3 business days)
- Make staff available for UAT and training sessions
- Provide sample data and documents for testing
- Arrange for user accounts and access credentials
- Ensure users have necessary devices and internet access
- Participate in weekly progress meetings
- Approve major milestones before proceeding to next phase
- Provide historical data if migration is needed (optional)
- Test the system during UAT phase and provide feedback
- Attend training sessions
- Designate system administrators

### 6.3 Joint Responsibilities

**Both parties will collaborate on:**
- Weekly progress review meetings
- Requirements clarification sessions
- UAT planning and execution
- Training schedule coordination
- Go-live planning and execution
- Issue prioritization and resolution

---

## 7. TECHNICAL SPECIFICATIONS

### 7.1 Technology Stack

**Frontend:**
- React 18.3.1 with TypeScript
- React Router 7.13.0 for navigation
- Tailwind CSS 4.1.12 for styling
- Recharts 2.15.2 for data visualization
- Radix UI component library
- Lucide React for icons

**Backend & Database:**
- Supabase (PostgreSQL 15+)
- Supabase Authentication
- Supabase Storage for file uploads
- Row-Level Security (RLS)
- Real-time subscriptions

**Deployment:**
- Vite 6.3.5 build system
- Modern web hosting (Vercel/Netlify recommended)
- HTTPS/SSL enabled
- CDN for static assets

### 7.2 System Requirements

**Server Requirements:**
- Cloud-hosted (Supabase managed)
- 99.9% uptime SLA
- Automated backups (daily)
- Minimum 10GB storage for files

**Client Requirements:**
- Modern web browser (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Internet connection (minimum 2 Mbps)
- Screen resolution: 1366x768 or higher (desktop), 375px+ (mobile)
- JavaScript enabled
- Cookies enabled

**Mobile Compatibility:**
- Responsive design for tablets and phones
- Touch-friendly interface
- Optimized for 3G/4G connections

### 7.3 Security Features

- Secure authentication (email/password with Supabase Auth)
- Role-based access control (RBAC)
- Row-level security on database
- Encrypted data transmission (HTTPS/SSL)
- Secure file storage with access controls
- Session management and auto-logout
- Audit trail for all critical operations
- Data backup and recovery procedures

### 7.4 Performance Standards

- Page load time: < 3 seconds on 4G connection
- Report generation: < 10 seconds for monthly reports
- File upload: Support up to 10MB per file
- Concurrent users: Support up to 50 simultaneous users
- Database queries: < 1 second response time
- Dashboard refresh: Real-time or < 5 seconds

---

## 8. ACCEPTANCE CRITERIA

### 8.1 Functional Acceptance Criteria

The system will be considered acceptable when:

**Staff Management:**
- [ ] Can add, edit, and deactivate staff members
- [ ] Can assign staff to specific hubs
- [ ] Can set different employment types and rates
- [ ] Can view complete staff directory

**Attendance Tracking:**
- [ ] Can record daily attendance for full-time staff
- [ ] Can view attendance history by staff and date
- [ ] Attendance correctly factors into payroll

**Cash Advances & Penalties:**
- [ ] Can record cash advances with amounts and dates
- [ ] Can record penalties with reasons
- [ ] Both correctly deduct from payroll

**Delivery Management:**
- [ ] Can upload delivery data (manual or file)
- [ ] Can assign deliveries to riders
- [ ] Can track delivery quantities and areas
- [ ] Can view delivery history

**Remittance Management:**
- [ ] Riders can submit remittance with proof
- [ ] System captures reference number and timestamp
- [ ] Can detect missing remittances
- [ ] Can detect short remittances

**Expense Management:**
- [ ] Can record expenses in all categories
- [ ] Can upload receipt images
- [ ] Can allocate expenses to specific hubs
- [ ] Can view expense history

**Payroll Automation:**
- [ ] Correctly calculates full-time staff salary based on attendance
- [ ] Correctly calculates rider pay based on deliveries
- [ ] Correctly deducts cash advances
- [ ] Correctly deducts penalties
- [ ] Generates accurate net pay amounts

**Financial Analytics:**
- [ ] Calculates expected income based on deliveries
- [ ] Tracks actual remittances
- [ ] Shows variance between expected and actual
- [ ] Calculates total expenses by category
- [ ] Computes profit/loss correctly

**Dashboards:**
- [ ] Admin dashboard shows all KPIs
- [ ] Charts and graphs display correctly
- [ ] Data updates in real-time or near real-time
- [ ] Hub Manager sees hub-specific data only
- [ ] Riders see personal data only

**Reports:**
- [ ] EOD reports generate with all required data
- [ ] Weekly reports show accurate summaries
- [ ] Monthly reports show financial statements
- [ ] All reports export to PDF correctly
- [ ] All reports export to Excel correctly
- [ ] Reports include timestamps and audit info

**Security:**
- [ ] Users can only access authorized features
- [ ] Riders cannot see other riders' data
- [ ] Hub Managers can only see their hub data
- [ ] Admin has full system access
- [ ] Sessions timeout after inactivity

**Usability:**
- [ ] All forms have clear labels and validation
- [ ] Error messages are clear and helpful
- [ ] Success confirmations appear for all actions
- [ ] Interface is intuitive and easy to navigate
- [ ] System works on mobile devices

### 8.2 Performance Acceptance Criteria

- [ ] Page load times meet specifications (< 3 seconds)
- [ ] Report generation completes within 10 seconds
- [ ] System handles 50 concurrent users without degradation
- [ ] File uploads work reliably for files up to 10MB
- [ ] Database queries return results in < 1 second

### 8.3 Documentation Acceptance Criteria

- [ ] User manuals cover all features clearly
- [ ] Technical documentation is complete and accurate
- [ ] Training videos are clear and comprehensive
- [ ] All deliverables are in specified formats

---

## 9. ASSUMPTIONS AND CONSTRAINTS

### 9.1 Assumptions

1. **Data Availability:**
   - Client will provide accurate business rules for salary calculations
   - Sample receipts and documents will be provided for testing
   - Any historical data for migration will be in usable format

2. **User Access:**
   - All users will have internet-connected devices
   - Users have basic computer literacy
   - Users will attend training sessions

3. **Business Rules:**
   - Payroll calculation rules are standardized and documented
   - Expense categories are finalized before development
   - Delivery rate per parcel is consistent or Client will provide rate table

4. **Infrastructure:**
   - Client approves use of Supabase as backend platform
   - Client has email addresses for all system users
   - Client can provide domain name if custom domain is required

5. **Scope:**
   - Requirements are stable after Phase 1 kickoff
   - Major scope changes will trigger change request process
   - Out-of-scope items will not be included without formal agreement

### 9.2 Constraints

1. **Technical Constraints:**
   - System dependent on Supabase uptime and availability
   - File uploads limited to 10MB per file
   - No offline functionality (requires internet connection)
   - Limited to web interface (no native mobile apps)

2. **Timeline Constraints:**
   - 7-week delivery timeline is fixed
   - Delays in Client feedback may impact timeline
   - UAT must be completed within allocated time

3. **Budget Constraints:**
   - Fixed-price project (unless change requests approved)
   - Hosting costs (Supabase) are separate from development
   - Third-party service fees not included

4. **Resource Constraints:**
   - Limited to agreed team size
   - Training limited to specified hours
   - Post-launch support limited to 2 weeks intensive support

5. **Regulatory Constraints:**
   - System does not guarantee compliance with tax regulations
   - Client responsible for legal compliance of data handling
   - Client responsible for employment law compliance

---

## 10. CHANGE MANAGEMENT

### 10.1 Change Request Process

1. **Request Submission:**
   - Client submits written change request via email
   - Request must include detailed description and justification

2. **Impact Analysis:**
   - Development team assesses impact on scope, timeline, and cost
   - Response provided within 3 business days

3. **Approval:**
   - Client approves or rejects impact assessment
   - If approved, MOA amendment is created and signed

4. **Implementation:**
   - Approved changes are integrated into project plan
   - Timeline and deliverables updated accordingly

### 10.2 Types of Changes

**In-Scope Refinements:**
- Minor UI/UX adjustments
- Clarifications of existing requirements
- Bug fixes
**These do not trigger change requests.**

**Out-of-Scope Changes:**
- New features not in original scope
- Integration with new systems
- Major workflow changes
**These require formal change requests.**

---

## 11. TESTING AND QUALITY ASSURANCE

### 11.1 Testing Phases

**Unit Testing (Week 3-5):**
- Test individual components and functions
- Verify calculations are accurate
- Validate data integrity

**Integration Testing (Week 5):**
- Test interactions between modules
- Verify data flows correctly
- Test file upload and storage

**User Acceptance Testing (Week 6):**
- Client tests all features
- Real-world scenario testing
- Feedback and issue reporting
- Sign-off on functionality

**Performance Testing (Week 6):**
- Load testing with multiple users
- Report generation performance
- File upload stress testing

**Security Testing (Week 6):**
- Access control verification
- Authentication testing
- Data privacy validation

### 11.2 Bug Severity Levels

**Critical (P1):**
- System crash or data loss
- Security vulnerability
- Core feature completely broken
**Resolution: Within 24 hours**

**High (P2):**
- Major feature impaired but workaround exists
- Incorrect calculations
- Data display issues
**Resolution: Within 3 business days**

**Medium (P3):**
- Minor feature issues
- UI/UX inconveniences
- Non-critical bugs
**Resolution: Within 5 business days**

**Low (P4):**
- Cosmetic issues
- Minor typos
- Enhancement requests
**Resolution: In next update or backlog**

---

## 12. SUPPORT AND MAINTENANCE

### 12.1 Warranty Period (Included in Project)

**Duration:** 2 weeks post-launch

**Coverage:**
- Bug fixes for issues discovered after go-live
- User support via email/chat during business hours
- Performance optimization if needed
- Minor UI/UX adjustments based on user feedback
- Training clarifications

**Response Times:**
- Critical issues: 4 hours
- High priority: 1 business day
- Medium/Low priority: 3 business days

### 12.2 Post-Warranty Support (Optional)

**Ongoing Maintenance Plan (Optional Monthly Retainer):**
- Continued bug fixes and updates
- Monthly system health checks
- Database optimization
- Security updates
- Feature enhancements (within monthly hour allocation)
- Priority support

**On-Demand Support (Optional Hourly Rate):**
- Ad-hoc feature requests
- System modifications
- Training for new users
- Report customizations

*Note: Post-warranty support terms and pricing to be discussed separately.*

---

## 13. PAYMENT TERMS STRUCTURE

### 13.1 Payment Schedule

*Note: Specific amounts to be agreed upon in MOA*

**Milestone-Based Payments:**

| Milestone | Percentage | Trigger Event |
|-----------|-----------|---------------|
| Contract Signing | 30% | MOA execution and project kickoff |
| Phase 1-2 Complete | 25% | Data capture and database modules approved |
| Phase 3-4 Complete | 25% | Automation and dashboard approved |
| UAT Passed & Go-Live | 15% | Client acceptance and production deployment |
| Project Handover | 5% | Final documentation and training delivered |

### 13.2 Payment Terms

- Invoices issued upon milestone completion
- Payment due within 15 days of invoice date
- Payments via bank transfer or agreed method
- Late payments may delay subsequent phases

### 13.3 Expenses (Billed Separately)

The following are NOT included in project cost:
- Supabase hosting fees (estimated $25-100/month based on usage)
- Domain registration and SSL certificate (if custom domain)
- Third-party API costs (if any future integrations)
- Training beyond agreed hours
- Travel expenses for on-site training (if required)

---

## 14. RISK MANAGEMENT

### 14.1 Identified Risks and Mitigation

| Risk | Probability | Impact | Mitigation Strategy |
|------|-------------|--------|---------------------|
| Requirement changes mid-project | Medium | High | Clear scope documentation, change management process |
| Client delays in feedback | Medium | Medium | Set SLAs for feedback, escalation process |
| Supabase service downtime | Low | Medium | Use reliable hosting, monitor uptime, have backup plan |
| Data migration issues | Low | High | Thorough testing, data validation, rollback plan |
| User adoption challenges | Medium | Medium | Comprehensive training, intuitive UI, ongoing support |
| Calculation errors in payroll | Low | High | Extensive testing, manual verification, audit trail |
| Security breach | Low | High | Strong authentication, encryption, regular security audits |
| Performance issues with growth | Medium | Medium | Scalable architecture, performance monitoring |

### 14.2 Contingency Plans

- **Timeline Delays:** Buffer time built into schedule, flexible resource allocation
- **Technical Issues:** Experienced development team, proven technology stack
- **Client Availability:** Asynchronous communication methods, recorded demos
- **Scope Creep:** Formal change management process, clear out-of-scope items

---

## 15. SUCCESS CRITERIA

The project will be considered successful when:

1. **All deliverables completed** as per Section 4
2. **UAT passed** with Client sign-off
3. **System deployed** to production and accessible
4. **Training completed** for all user groups
5. **Documentation delivered** in specified formats
6. **Performance metrics met** as per Section 7.4
7. **Zero critical bugs** remaining at handover
8. **Client satisfaction** expressed in writing

---

## 16. SIGN-OFF AND APPROVAL

This document outlines the complete scope of work and deliverables for the SPX Logistics Business Monitoring System. Both parties agree to the terms outlined herein.

**Client Approval:**

```
Name: _________________________________
Title: _________________________________
Signature: _____________________________
Date: __________________________________
```

**Development Team Approval:**

```
Name: _________________________________
Title: _________________________________
Signature: _____________________________
Date: __________________________________
```

---

## APPENDIX A: GLOSSARY

| Term | Definition |
|------|------------|
| **FMS** | Fleet Management System - SPX's system for tracking deliveries |
| **EOD** | End of Day - Daily operational report |
| **MOOE** | Maintenance and Other Operating Expenses |
| **UAT** | User Acceptance Testing - Final testing phase by Client |
| **RLS** | Row-Level Security - Database security feature |
| **KPI** | Key Performance Indicator - Business metrics |
| **SLA** | Service Level Agreement - Performance guarantees |
| **RBAC** | Role-Based Access Control - Security model |

---

## APPENDIX B: CONTACT INFORMATION

**Project Stakeholders:**

*To be filled in upon MOA execution*

**Client:**
- Primary Contact:
- Email:
- Phone:
- Alternate Contact:

**Development Team:**
- Project Manager:
- Email:
- Phone:
- Technical Lead:

**Escalation:**
- Client Executive:
- Developer Executive:

---

## DOCUMENT REVISION HISTORY

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | March 31, 2026 | Project Team | Initial document creation for MOA |

---

**END OF DOCUMENT**

*This document is confidential and proprietary. It may not be shared or distributed without written consent from both parties.*
