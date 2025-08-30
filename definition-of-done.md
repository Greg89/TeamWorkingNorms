# Definition of Done

**Team Name:** [TEAM NAME]  
**Project/Product:** [PROJECT NAME]  
**Date Created:** [DATE]  
**Last Updated:** [DATE]  
**Next Review:** [DATE]

---

## 🎯 Purpose

The Definition of Done (DoD) ensures that all team members have a shared understanding of what it means for work to be "complete." This creates consistency, quality, and transparency in our delivery process.

## 📋 General Definition of Done

For any work item (User Story, Task, Bug Fix) to be considered "Done," it must meet ALL of the following criteria:

### ✅ Development Requirements

#### Code Quality
- [ ] **Code Review Completed** - At least [X] team members have reviewed and approved
- [ ] **Coding Standards Met** - Follows team's coding conventions and style guide
- [ ] **No Critical Security Issues** - Security scan passed (if applicable)
- [ ] **Performance Requirements Met** - Meets agreed performance benchmarks
- [ ] **Code Coverage** - Maintains minimum [X]% test coverage

#### Technical Implementation
- [ ] **All Acceptance Criteria Met** - Every acceptance criteria is demonstrably satisfied
- [ ] **Error Handling Implemented** - Appropriate error handling and edge cases covered
- [ ] **Logging Added** - Relevant logging for debugging and monitoring
- [ ] **Configuration Externalized** - No hard-coded values that should be configurable
- [ ] **Database Changes** - Migration scripts created and tested (if applicable)

### 🧪 Testing Requirements

#### Automated Testing
- [ ] **Unit Tests Written** - All new code has appropriate unit tests
- [ ] **Unit Tests Pass** - All tests pass in local and CI environment
- [ ] **Integration Tests** - Component integration tests written and passing
- [ ] **API Tests** - API endpoints tested (if applicable)
- [ ] **Regression Tests Pass** - Existing functionality not broken

#### Manual Testing
- [ ] **Developer Testing** - Developer has tested the functionality locally
- [ ] **Cross-browser Testing** - Tested on [list supported browsers] (if web-based)
- [ ] **Mobile Responsiveness** - Tested on mobile devices (if applicable)
- [ ] **Accessibility Testing** - Basic accessibility checks completed
- [ ] **User Acceptance Testing** - Product Owner/Stakeholder approval

### 📚 Documentation Requirements

#### Code Documentation
- [ ] **Code Comments** - Complex logic documented with clear comments
- [ ] **README Updated** - Setup and running instructions current
- [ ] **API Documentation** - API changes documented (if applicable)
- [ ] **Architecture Decision Records** - Significant decisions documented (if applicable)

#### User Documentation
- [ ] **User Guide Updated** - End-user documentation reflects changes
- [ ] **Help Documentation** - Context-sensitive help updated (if applicable)
- [ ] **Training Materials** - Updated for significant workflow changes

### 🚀 Deployment Requirements

#### Environment Preparation
- [ ] **Deployed to Staging** - Successfully deployed to staging environment
- [ ] **Staging Verification** - Functionality verified in staging environment
- [ ] **Environment Configuration** - Production environment configured properly
- [ ] **Database Updates** - Database migrations tested and ready
- [ ] **Third-party Dependencies** - External dependencies configured

#### Release Readiness
- [ ] **Deployment Script Tested** - Deployment process validated
- [ ] **Rollback Plan** - Clear rollback procedure documented
- [ ] **Monitoring in Place** - Appropriate monitoring and alerting configured
- [ ] **Feature Flags** - Feature toggles implemented (if applicable)

### 🏷️ Administrative Requirements

#### Project Management
- [ ] **Story Points Updated** - Time tracking and estimates updated
- [ ] **Sprint Board Updated** - Task moved to appropriate column
- [ ] **Dependencies Resolved** - All blocking dependencies addressed
- [ ] **Stakeholder Communication** - Relevant parties notified of completion

#### Compliance & Governance
- [ ] **Security Review** - Security requirements verified (if applicable)
- [ ] **Compliance Check** - Regulatory requirements met (if applicable)
- [ ] **Privacy Impact** - Privacy implications assessed (if applicable)
- [ ] **Legal Review** - Legal requirements validated (if applicable)

---

## 🎯 Role-Specific Definitions of Done

### User Stories
In addition to the general DoD, User Stories must also have:
- [ ] **Demo Prepared** - Ready to demonstrate to stakeholders
- [ ] **User Journey Tested** - End-to-end user experience validated
- [ ] **Business Value Confirmed** - Success metrics identified and measurable

### Bug Fixes
In addition to the general DoD, Bug Fixes must also have:
- [ ] **Root Cause Identified** - Understanding of what caused the bug
- [ ] **Preventive Measures** - Steps taken to prevent similar issues
- [ ] **Regression Tests Added** - Tests added to prevent bug recurrence
- [ ] **Bug Report Updated** - Original bug report updated with resolution details

### Technical Tasks
In addition to the general DoD, Technical Tasks must also have:
- [ ] **Technical Documentation** - Architecture or technical decisions documented
- [ ] **Impact Assessment** - Impact on system performance and scalability assessed
- [ ] **Monitoring Added** - Appropriate monitoring for new infrastructure/services

---

## 🔧 Environment-Specific Requirements

### Development Environment
- [ ] **Local Testing** - Functionality works in development environment
- [ ] **Code Committed** - All code committed to version control
- [ ] **Branch Ready** - Development branch ready for merging

### Staging Environment
- [ ] **Staging Deployment** - Successfully deployed without issues
- [ ] **Data Migration** - Test data migration completed (if applicable)
- [ ] **Integration Testing** - External integrations tested in staging

### Production Environment
- [ ] **Production Deployment** - Zero-downtime deployment completed
- [ ] **Production Verification** - Functionality verified in production
- [ ] **Performance Monitoring** - Performance metrics within acceptable ranges
- [ ] **User Acceptance** - No critical issues reported within [X hours]

---

## 🚨 Exceptions & Escalation

### When DoD Can Be Modified
- **Emergency Fixes:** Critical production issues may have abbreviated DoD
- **Prototype Work:** Proof-of-concept work may have reduced requirements
- **Technical Debt:** Intentional technical debt must be documented in backlog

### Escalation Process
1. **Team Discussion:** If DoD cannot be met, discuss with team
2. **Product Owner:** Escalate to PO for business priority decisions
3. **Technical Lead:** Escalate to tech lead for technical constraint decisions
4. **Document Exception:** Any DoD exceptions must be documented with rationale

---

## 📊 Quality Gates

### Automated Quality Gates
Our CI/CD pipeline enforces these quality gates:
- [ ] **Build Success** - Code compiles without errors
- [ ] **Test Coverage** - Minimum [X]% coverage maintained
- [ ] **Security Scan** - No high-severity security vulnerabilities
- [ ] **Performance Tests** - Response time within [X] seconds
- [ ] **Code Quality** - SonarQube/CodeClimate score above [X]

### Manual Quality Gates
These require human verification:
- [ ] **Code Review Approval** - Peer review completed
- [ ] **Product Owner Sign-off** - Business requirements validated
- [ ] **UX Review** - User experience standards met (if applicable)

---

## 🔄 DoD Maintenance

### Regular Reviews
- **Sprint Retrospectives:** Assess if DoD is being followed and is effective
- **Quarterly Reviews:** Formal review to update DoD based on learnings
- **Tool Updates:** When tools change, update DoD accordingly

### Continuous Improvement
- Track DoD compliance and identify improvement opportunities
- Gather feedback from team members on DoD effectiveness
- Adjust DoD based on quality metrics and incident analysis

### Version Control
- All DoD changes must be committed to version control
- Changes require team consensus
- Communicate changes to all stakeholders

---

## 📈 Metrics & Monitoring

### DoD Compliance Metrics
- **Compliance Rate:** Percentage of stories meeting DoD criteria
- **Escaped Defects:** Bugs found after "Done" declaration
- **Cycle Time:** Time from development start to production deployment
- **Rework Rate:** Percentage of stories requiring rework

### Quality Indicators
- **Customer Satisfaction:** User feedback on delivered features
- **System Stability:** Production incident frequency
- **Performance:** System response times and availability
- **Team Velocity:** Sustainable delivery pace

---

## ✍️ Team Agreement

We, the [TEAM NAME] team, agree to follow this Definition of Done for all our work. We understand that this is a living document that will evolve with our team and project needs.

**Team Signatures:**

| Name | Role | Signature | Date |
|------|------|-----------|------|
| [Name] | [Role] | _________________ | _______ |
| [Name] | [Role] | _________________ | _______ |
| [Name] | [Role] | _________________ | _______ |

---

*"Done means done. When we say something is done, it means it's ready for production and meets all our quality standards."*

**Last Review:** [DATE]  
**Next Scheduled Review:** [DATE]
