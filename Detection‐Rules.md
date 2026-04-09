InfraScan currently includes **19 Cost Optimization Rules** and **100+ Security Checks**:

### Cost Examples
- **COST-001**: Old generation instances (t2, m3, c4, r3)
- **COST-002**: Over-provisioned large instances
- **COST-004**: Expensive Provisioned IOPS (io1/io2)
- **COST-009**: Old generation storage (gp2 vs gp3)
- **COST-011**: Missing AWS budgets

### Security Examples
- S3 buckets without encryption
- IAM policies with wildcard permissions
- Security groups with open SSH ports (22)
- Hardcoded secrets and passwords