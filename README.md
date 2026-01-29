# 🌱 Masakhane - Connecting Farmers & Investors

A full-stack web application connecting African farmers and investors through a swipe-based matching platform. Built with Node.js backend, React-like frontend, and deployed on AWS infrastructure.

**[Live Demo](#deployment) | [API Documentation](#api-endpoints) | [Architecture](#architecture) | [Getting Started](#quick-start)**

---

## 📋 Overview

Masakhane is a platform designed to bridge the gap between farmers seeking investment and investors looking for agricultural opportunities. The application provides a Tinder-like interface where:
- **Farmers** can showcase their profiles, pitch ideas, and connect with investors
- **Investors** can browse farmer profiles and identify potential investment opportunities
- **Automatic matching** occurs when both parties show mutual interest

### Tech Stack
- **Frontend**: Vanilla JavaScript, HTML5, CSS3 (hosted on AWS S3 + CloudFront)
- **Backend**: Node.js with Express.js (deployed on AWS Lambda)
- **Database**: AWS DynamoDB (NoSQL)
- **Infrastructure**: Terraform (Infrastructure as Code)

---

## 🏗️ Architecture

The application follows a serverless, distributed architecture optimized for scalability and cost-efficiency:

```
┌─────────────────────────────────────┐
│  CloudFront (Global CDN)            │
│  ↓ Edge locations for fast delivery │
├─────────────────────────────────────┤
│  S3 Bucket (Static Assets)          │
│  • index.html, CSS, JavaScript      │
│  • Encrypted with AES-256           │
├─────────────────────────────────────┤
│  API Gateway v2                     │
│  ↓ HTTPS secured endpoints          │
├─────────────────────────────────────┤
│  Lambda Functions (Express.js)      │
│  ↓ Auto-scaling, pay-per-request    │
├─────────────────────────────────────┤
│  DynamoDB Tables                    │
│  • MasakhaneUsers                   │
│  • MasakhaneSwipes                  │
│  • MasakhaneMatches                 │
└─────────────────────────────────────┘
```

### Why This Architecture?

**Cost-Effective**
- Pay only for what you use (serverless model)
- No EC2 instances to manage
- DynamoDB on-demand pricing scales with usage

**Highly Scalable**
- Lambda auto-scales with traffic
- CloudFront caches assets globally
- DynamoDB handles millions of requests per second

**Secure**
- S3 buckets private by default, CloudFront via Origin Access Control
- HTTPS encryption on all endpoints
- IAM-based access control (principle of least privilege)
- DynamoDB only accessible to Lambda

**Low Maintenance**
- AWS manages all infrastructure
- Automatic backups and disaster recovery
- Built-in monitoring and logging

---

## 🚀 Quick Start

### Prerequisites
- **AWS Account** (with credentials configured)
- **Terraform** (v1.0+)
- **Node.js** (v14+) - for local development
- **AWS CLI** (optional, for manual DynamoDB operations)

### Installation & Deployment

#### 1. Clone and Configure
```bash
git clone <repository-url>
cd AWS-Project
```

#### 2. Set Up Terraform Variables
Create a `terraform.tfvars` file (or use environment variables):
```hcl
aws_region = "us-east-1"
environment = "production"
```

#### 3. Deploy Infrastructure
```bash
terraform init
terraform plan
terraform apply
```

Terraform will create:
- S3 bucket + CloudFront distribution
- DynamoDB tables (Users, Swipes, Matches)
- Lambda function with API Gateway
- IAM roles and security configurations

#### 4. Seed Initial Data
```bash
cd source-repo
npm install
npm run seed
```

This populates DynamoDB with sample farmers and investors.

#### 5. Deploy Frontend
```bash
# Get the API Gateway URL from Terraform output
terraform output api_gateway_invoke_url

# The frontend will be automatically available at the CloudFront URL
# Update API_BASE_URL in public/script.js if deploying locally
```

---

## 📡 API Endpoints

The backend provides a RESTful API for user management, swiping, and matching:

### User Management
```
GET    /api/users                 # Get all users (farmers & investors)
GET    /api/users/{id}            # Get specific user
POST   /api/users                 # Create new user
GET    /api/users/{id}/potential-matches  # Get suggested matches
GET    /api/users/{id}/matches    # Get confirmed matches
```

### Interactions
```
POST   /api/swipe                 # Record a swipe (like/dislike)
GET    /api/health                # Health check endpoint
```

### Request/Response Examples

**Create a User:**
```json
POST /api/users
{
  "name": "John Mwangi",
  "type": "farmer",           // "farmer" or "investor"
  "location": "Kenya",
  "experience": "10 years in maize production",
  "pitch": "Seeking investment for drought-resistant crop innovation",
  "img": "https://example.com/avatar.jpg"
}
```

**Record a Swipe:**
```json
POST /api/swipe
{
  "userId": "farmer123",
  "targetId": "investor456",
  "action": "like"              // "like" or "dislike"
}
```

---

## 🗂️ Project Structure

```
AWS-Project/
├── terraform/                    # Infrastructure as Code
│   ├── main.tf                  # DynamoDB tables
│   ├── lambda.tf                # Lambda + API Gateway
│   ├── ec2.tf                   # Compute resources
│   ├── networking.tf            # VPC, subnets, routing
│   ├── security.tf              # Security groups
│   ├── rds.tf                   # Database resources
│   ├── loadbalancer.tf          # Load balancing
│   ├── S3.tf                    # S3 buckets + CloudFront
│   ├── variables.tf             # Input variables
│   ├── outputs.tf               # Output values
│   └── providers.tf             # AWS provider config
│
├── source-repo/                  # Application code
│   ├── server.js                # Express.js server
│   ├── handler.js               # Lambda handler
│   ├── db.js                    # DynamoDB operations
│   ├── seed.js                  # Database seeding
│   ├── package.json             # Dependencies
│   │
│   └── public/                  # Frontend files
│       ├── index.html           # Main page
│       ├── script.js            # JavaScript logic
│       └── style.css            # Styling
│
└── README.md                    # This file
```

---

## 🔧 Local Development

### Running the Backend Locally

```bash
cd source-repo

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your AWS credentials

# Start development server
npm run dev

# The server will run on http://localhost:3000
```

### Frontend Development

The frontend can be tested locally by opening `source-repo/public/index.html` in your browser or serving it with a local HTTP server:

```bash
cd source-repo/public
python -m http.server 8000
# Open http://localhost:8000
```

**Note:** For API calls to work locally, ensure the backend is running and update the `API_BASE_URL` in `script.js`.

---

## 🔐 Security & Best Practices

### Infrastructure Security
- ✅ S3 buckets are private with encryption (AES-256)
- ✅ CloudFront uses Origin Access Control (OAC) for S3 access
- ✅ API Gateway endpoints use HTTPS only
- ✅ DynamoDB access restricted to Lambda functions via IAM
- ✅ IAM roles follow principle of least privilege

### Application Security
- ✅ Environment variables for sensitive data (AWS credentials)
- ✅ CORS enabled for frontend access
- ✅ Input validation on API endpoints
- ✅ Error handling without exposing sensitive details

### Recommended Enhancements
- Add AWS Cognito for user authentication
- Implement API key or OAuth2 for third-party access
- Enable CloudTrail for audit logging
- Set up AWS WAF rules on API Gateway
- Use AWS Secrets Manager for credential rotation

---

## 📊 Monitoring & Observability

The infrastructure includes comprehensive monitoring:

### CloudWatch
- **Logs**: Capture Lambda execution, errors, and debug info
- **Metrics**: Monitor API latency, DynamoDB throughput, Lambda invocations
- **Dashboards**: Real-time system health overview
- **Alarms**: Notifications for errors or performance issues

### Performance Optimization
- CloudFront caches assets at edge locations globally
- DynamoDB on-demand pricing auto-scales with traffic
- Lambda functions scale automatically
- API Gateway provides request throttling and caching

### View Metrics
```bash
# Using AWS CLI
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Duration \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average,Maximum
```

---

## 💰 Cost Estimation

### Typical Monthly Costs (Low Usage)
- **S3 Storage**: ~$0.25 (static assets)
- **CloudFront**: ~$1-5 (depends on bandwidth)
- **Lambda**: ~$2-10 (1M requests included free)
- **DynamoDB**: ~$5-15 (on-demand pricing)
- **API Gateway**: ~$3.50 (1M requests included free)

**Total**: ~$15-40/month for low-to-medium traffic

Use AWS Cost Explorer to track actual spending.

---

## 🔄 Integration Status

All integration between frontend and backend is **complete**:
- ✅ Frontend fetches users from `/api/users`
- ✅ Swipe actions post to `/api/swipe`
- ✅ Matches displayed from `/api/users/{id}/matches`
- ✅ Error handling and fallback UI implemented
- ✅ Loading states for API calls

---

## 🐛 Troubleshooting

### API Gateway Returns 502 Bad Gateway
- Check Lambda function logs in CloudWatch
- Verify DynamoDB table names match configuration
- Ensure Lambda has correct IAM permissions

### Frontend Cannot Connect to API
- Verify CloudFront domain and API Gateway URL
- Check browser console for CORS errors
- Ensure API Gateway CORS is enabled

### DynamoDB Table Not Found
- Confirm tables exist: `aws dynamodb list-tables --region us-east-1`
- Verify table names in `db.js` match Terraform output
- Check IAM permissions for Lambda execution role

### High Costs
- Review DynamoDB usage in CloudWatch
- Check for runaway Lambda invocations
- Monitor S3 and CloudFront bandwidth

---

## 📚 Resources

- [AWS DynamoDB Documentation](https://docs.aws.amazon.com/dynamodb/)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Express.js Documentation](https://expressjs.com/)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/reference/)

---

## 📝 License

This project is licensed under the MIT License. See LICENSE file for details.

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📧 Support & Contact

For issues, questions, or feedback:
- Open an issue on GitHub
- Contact: katlephuting@gmail.com
- Project Lead: Katleho Lephuting

---

**Last Updated**: 29 January 2026
**Version**: 1.0.0

Performance testing shows that CloudFront reduces latency for frontend delivery, while DynamoDB’s on-demand scaling ensures consistent backend performance.

---

## Deployment Instructions
1. **Provision Infrastructure**
   ```bash
   terraform init
   terraform apply

npm run build
aws s3 sync ./frontend/build s3://$(terraform output -raw s3_bucket_name) --delete
cd backend
zip -r backend.zip .
aws lambda update-function-code \
  --function-name masakhane-backend \
  --zip-file fileb://backend.zip
aws cloudfront create-invalidation \
  --distribution-id $(terraform output -raw cloudfront_distribution_id) \
  --paths "/*"
Known Limitations
Lambda cold starts may add slight latency under low traffic.

Packaging large dependencies for Lambda can increase deployment complexity.

Lambda functions have a maximum timeout of 15 minutes, restricting long-running tasks.

Heavy reliance on AWS services may limit portability to other cloud providers.

Current caching is limited to CloudFront; backend caching is not yet implemented.

Future Improvements
Add custom domains for API Gateway and CloudFront.

Implement authentication and authorization with AWS Cognito.

Enhance CI/CD pipelines with automated rollback support.

Introduce ElastiCache (Redis) for backend query caching.

Add distributed tracing with AWS X-Ray.

Expand to multi-region deployments for disaster recovery.

Implement S3 lifecycle rules to optimize storage costs.

License
This project is licensed under the MIT License. See the LICENSE file for details.
