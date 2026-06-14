[Dubizzle Jobs Details Scraper](https://apify.com/ecomscrape/dubizzle-jobs-details-scraper?fpr=data)

# Contact

If you encounter any issues or need to exchange information, please feel free to contact us through the following link:

[My profile](https://apify.com/ecomscrape)

# Dubizzle Jobs Details Scraper: Extract Complete Jobs Data Efficiently

## Introduction

Dubizzle.com stands as UAE's premier classifieds platform, connecting millions of users with job opportunities across all seven emirates. In today's competitive recruitment landscape, accessing detailed job market data manually becomes time-consuming and inefficient. The Dubizzle Jobs Details Scraper addresses this challenge by automating the extraction of comprehensive job information, enabling HR professionals, recruiters, and market researchers to gather valuable employment data at scale.

Whether you're analyzing salary trends, monitoring competitor hiring patterns, or building recruitment databases, this scraper transforms hours of manual browsing into minutes of automated data collection.

## Scraper Overview

The Dubizzle Jobs Details Scraper is a professional-grade data extraction tool designed specifically for UAE's job market. Built with enterprise-level features including proxy rotation and retry mechanisms, it ensures reliable data collection while respecting platform guidelines.

**Key Strengths:**

- Handles multiple job URLs simultaneously
- Residential proxy support to prevent detection
- Automatic retry mechanism for failed requests
- Comprehensive data extraction covering 40+ fields
- Structured JSON output for easy integration

**Target Users:**

- Recruitment agencies and HR departments
- Market research firms
- Business intelligence analysts
- Academic researchers studying employment trends

## Input and Output Specifications

Example url 1: [https://dubai.dubizzle.com/jobs/automotive/2025/7/29/service-advisor-specialized-mercedes-benz-2-140---18f88a3a0c7040608c43be818045a5a8/](https://dubai.dubizzle.com/jobs/automotive/2025/7/29/service-advisor-specialized-mercedes-benz-2-140---18f88a3a0c7040608c43be818045a5a8/)

Example url 2: [https://dubai.dubizzle.com/jobs/automotive/2025/7/30/waterless-car-wash-expert-2-278---655ad9fef91449ef8b96dd107e8ad8e1/](https://dubai.dubizzle.com/jobs/automotive/2025/7/30/waterless-car-wash-expert-2-278---655ad9fef91449ef8b96dd107e8ad8e1/)

Example url 3: [https://sharjah.dubizzle.com/jobs/cook-chef/2025/7/19/pit-master-head-chef-12-153---0dd8794f6fdc42eb91a48064a6c70d5e/](https://sharjah.dubizzle.com/jobs/cook-chef/2025/7/19/pit-master-head-chef-12-153---0dd8794f6fdc42eb91a48064a6c70d5e/)

Example Screenshot of Jobs information page:

![](https://images.apifyusercontent.com/gIssjOXOR7YPARlmSl6z0VUGmbNRPGj_gULU0-_Bef0/w:1800/cb:1/aHR0cHM6Ly9pLnBvc3RpbWcuY2MvdkRGYmRIOEwvU2NyZWVuc2hvdC1mcm9tLTIwMjUtMDgtMDEtMTctMzMtMTEucG5n.webp)

### Input Format

The scraper accepts a JSON configuration that includes essential parameters for reliable data collection. The input requires an array of Jobs detail page URLs from dubizzle, along with configuration options for retry attempts and proxy settings.

```
{
  "max_retries_per_url": 2, // Maximum waiting time when accessing the links you provided.
  "proxy": { // Add a proxy to ensure that during the data collection process, you are not detected as a bot.
    "useApifyProxy": true,
    "apifyProxyGroups": [
      "RESIDENTIAL" 
    ],
    "apifyProxyCountry": "SG" // You should choose an Country that coincides with the Country you want to collect data from
  },
  "urls": [ // Links to Jobs information pages.
    "https://dubai.dubizzle.com/jobs/automotive/2025/7/29/service-advisor-specialized-mercedes-benz-2-140---18f88a3a0c7040608c43be818045a5a8/",
    "https://dubai.dubizzle.com/jobs/automotive/2025/7/30/waterless-car-wash-expert-2-278---655ad9fef91449ef8b96dd107e8ad8e1/",
    "https://sharjah.dubizzle.com/jobs/cook-chef/2025/7/19/pit-master-head-chef-12-153---0dd8794f6fdc42eb91a48064a6c70d5e/"
  ]
}
```

**Configuration Parameters:**

- `max_retries_per_url`: Sets the maximum number of retry attempts (recommended: 2) when accessing provided URLs, ensuring reliability when dealing with temporary network issues or rate limiting
- `proxy`: Essential proxy configuration to avoid bot detection, including Apify proxy settings with residential IP rotation and country-specific targeting (recommended: match target market country)

**URL Requirements:**

The `urls` array accepts Dubizzle jobs detail page URLs.

### Output Format and Data Fields Explanation

You get the output from the Dubizzle Jobs Details Scraper stored in a tab. The following is an example of the Information Fields collected after running the Actor.

```
[ // List of Jobs information
  {
  "is_coming_soon": false,
  "job_role": "Automotive Advisor",
  "name": "Service advisor specialized mercedes benz",
  "listing_id": 39838,
  "max_quantity": 0,
  "price": {
    "currency": "",
    "formatted": "",
    "raw": ""
  },
  "categories": [
    {
      "id": "90652bc3-1ef1-48b9-96db-15498d34ad8c",
      "full_slug": "jobs",
      "legacy_id": 4,
      "name": "Jobs",
      "slug": "jobs"
    },
    {
      "id": "990e36d9-b9c0-458c-88fc-51a55cb9231f",
      "full_slug": "jobs/automotive",
      "legacy_id": 2079,
      "name": "Automobile",
      "slug": "automotive"
    }
  ],
  "action_urls": {
    "inspection": "https://vas.dubizzle.com/inspection/",
    "upgrade": "https://dubai.dubizzle.com/en/kombi/upgrade/39838/2079/",
    "upgrade_urls": {
      "web": "",
      "app": ""
    },
    "car_report_url": null
  },
  "short_url": "https://dubizzle.com/s/HEKW8",
  "photos_combined": [],
  "stock_level": "out_of_stock",
  "discount_percentage": "0",
  "pre_discount_price": "0",
  "is_remote_job": false,
  "is_export_car": false,
  "tracking": {
    "neighbourhood": {
      "id": 62509,
      "name": "Al Quoz Industrial Area 3"
    },
    "legacy_id": 39838
  },
  "uuid": "18f88a3a0c7040608c43be818045a5a8",
  "listing_uuid": "18f88a3a-0c70-4060-8c43-be818045a5a8",
  "is_reserved": false,
  "is_editable": false,
  "is_ai_paa": false,
  "is_cotw_booked": false,
  "inventory_type": "",
  "absolute_url": "https://dubai.dubizzle.com/jobs/automotive/2025/7/29/service-advisor-specialized-mercedes-benz-2-140---18f88a3a0c7040608c43be818045a5a8/",
  "expired_timestamp": 1756417962,
  "is_chat_enabled": false,
  "company": {
    "name": "Confidential",
    "logo": null,
    "is_confidential": true,
    "url": ""
  },
  "details": {
    "primary": [
      {
        "label": "Monthly Salary",
        "value": "4,000 - 5,999",
        "slug": "salary"
      },
      {
        "label": "Remote Job",
        "value": "No",
        "slug": "remote_job"
      },
      {
        "label": "Employment Type",
        "value": "Full Time",
        "slug": "required_commitment"
      },
      {
        "label": "Gender",
        "value": "Any",
        "slug": "gender"
      },
      {
        "label": "Minimum Work Experience",
        "value": "2-5 Years",
        "slug": "required_work_experience"
      }
    ],
    "make_model_trim": [],
    "rental_details": [],
    "secondary": [
      {
        "label": "Minimum Education Level",
        "value": "N/A",
        "slug": "required_education_level"
      },
      {
        "label": "Language",
        "value": "Russian, English, Arabic",
        "slug": "lang"
      },
      {
        "label": "Company Size",
        "value": "11-50",
        "slug": "company_size"
      },
      {
        "label": "Benefits",
        "value": "Accommodation, Company Visa, As per UAE law",
        "slug": "benefits"
      },
      {
        "label": "Skills",
        "value": "Excellent Sales Skills",
        "slug": "skills"
      }
    ],
    "requirements": []
  },
  "posted_timestamp": 1753826035,
  "is_verified_business": false,
  "photos": [],
  "is_featured": true,
  "location": {
    "id": [
      62509,
      62669,
      84,
      199,
      4
    ],
    "name": "Al Quoz Industrial Area 3, Al Quoz Industrial Area, Al Quoz, Dubai, UAE",
    "coordinates": {
      "lat": "25.12625600",
      "lng": "55.21849569"
    }
  },
  "encoded_object_id": "aXRlbTo0OjI6MjA3OTozOTgzOA==",
  "meta_description": null,
  "show_car_finance": false,
  "seller_account_type": "IN",
  "long_description": null,
  "breadcrumbs": [
    {
      "label": {
        "en": "Jobs",
        "ar": "وظائف شاغرة"
      },
      "path": "jobs/"
    },
    {
      "label": {
        "en": "Automobile",
        "ar": "السيارات"
      },
      "path": "jobs/automotive/"
    },
    {
      "label": {
        "en": "Automotive Advisor",
        "ar": "مرشد مركبات"
      },
      "path": "jobs/automotive/s/role/automotive-advisor/"
    }
  ],
  "description": " Job Responsibilities:<br>\t•\tGreet customers and understand vehicle concerns clearly<br>\t•\tPrepare accurate job cards and coordinate with technicians<br>\t•\tExplain service options, quotes, and timelines to clients<br>\t•\tEnsure timely updates and follow-ups with customers<br>\t•\tMaintain high customer satisfaction and resolve complaints<br>\t•\tWork closely with workshop management to ensure smooth operations<br><br>⸻<br><br>✅ Requirements:<br>\t•\tMinimum 2 years of experience as a Service Advisor (Mercedes or German brands preferred)<br>\t•\tStrong communication in English (Arabic is a plus)<br>\t•\tKnowledge of vehicle service procedures and repair workflows<br>\t•\tComputer-literate (GaragePlug, WinWorks, or similar software)<br>\t•\tPresentable, organized, and customer-oriented<br>\t•\tUAE driving license is an advantage<br>",
  "object_id": "item:4:2:2079:39838",
  "is_verified_user": true,
  "is_cotd_booked": false,
  "content_type_id": 438,
  "inspection_status": "not_available",
  "is_promoted": false,
  "lister": {
    "legacy_id": 17797364,
    "is_sms_enabled": true,
    "is_facebook_verified": false,
    "encrypted_user_id": "khhf4itdahQ2IBUOE4U7QkN3HkAC7NfigbhhRQvq-58=",
    "id": "95c5e928-8f1a-49e5-87d1-22810e3aff24",
    "is_agent": false,
    "first_name": "khalil",
    "last_name": "hadjoudj",
    "auto_agent_id": null,
    "is_email_verified": true,
    "is_verified_business": false,
    "initials": "KH",
    "joined_timestamp": 1646697404,
    "business": null,
    "photo_url": "https://dbz-images.dubizzle.com/images/2023/03/06/3d178dbc3b7043bb97777a05d1afd0f9-.jpg?impolicy=up",
    "is_whatsapp_enabled": false,
    "active_listings_count": 0,
    "agent_type": null,
    "is_phone_number_verified": true,
    "name": "khalil hadjoudj",
    "is_verified_user": true
  }
}, // ... Many other Jobs details
]
```

The scraper returns detailed job information in structured format with 40+ data fields:

**Core Job Information:**

- **Job Role**: Position title as advertised
- **Name**: Job posting headline
- **Company**: Employer name and details
- **Location**: Geographic placement (emirate/city)
- **Description/Long Description**: Full job requirements and responsibilities

**Technical Metadata:**

- **Listing ID**: Unique identifier for tracking
- **UUID/Listing UUID**: System-generated identifiers
- **Object ID/Encoded Object ID**: Platform-specific references
- **Absolute URL**: Complete link to listing
- **Short URL**: Shortened version for sharing

**Business Intelligence Fields:**

- **Price**: Salary information (when disclosed)
- **Categories**: Job classification tags
- **Posted Timestamp**: Publication date and time
- **Expired Timestamp**: Listing expiration date
- **Verified Business/User**: Employer verification status
- **Seller Account Type**: Type of posting account

**Platform Features:**

- **Featured/Promoted**: Premium listing status
- **Chat Enabled**: Communication options available
- **Remote Job**: Work-from-home availability
- **Photos/Photos Combined**: Visual content associated with listing

## Usage Guide

**Step-by-Step Process:**

1. **Prepare URLs**: Collect direct links to Dubizzle job postings you want to scrape
2. **Configure Proxy**: Set residential proxy with appropriate country (UAE/nearby regions recommended)
3. **Set Retry Limit**: Use 2-3 retries to handle temporary access issues
4. **Execute Scraper**: Run the tool and monitor progress
5. **Process Results**: Import JSON output into your analysis platform

**Best Practices:**

- Use residential proxies from UAE or neighboring countries for better access
- Limit concurrent requests to avoid overwhelming the platform
- Regularly update your URL list as job postings expire
- Validate extracted data for completeness before analysis

**Common Issues:**

- **Empty Results**: Check if URLs are direct job listing links, not search pages
- **Access Denied**: Verify proxy configuration and country settings
- **Incomplete Data**: Some fields may be empty if not provided in the original listing

## Benefits and Applications

**Time Efficiency**: Automate data collection that would typically require hours of manual browsing and copying.

**Market Intelligence**: Analyze salary trends, popular job categories, hiring patterns, and company activity across UAE's job market.

**Competitive Analysis**: Monitor competitor hiring activities, job requirements, and compensation packages.

**Research Applications**: Support academic studies on employment trends, economic development, and labor market dynamics in the UAE.

**Business Value**: Enable data-driven recruitment strategies, market positioning, and competitive intelligence gathering.

## Conclusion

The Dubizzle Jobs Details Scraper provides essential automation for UAE job market analysis. With its comprehensive data extraction capabilities and professional-grade features, it transforms manual research into efficient, scalable data collection processes.

Ready to streamline your job market research? Configure your scraper today and unlock valuable insights from UAE's leading employment platform.

# Related Actors

- [**Dubizzle Product Search Scraper**](https://apify.com/ecomscrape/dubizzle-product-search-scraper): A specialized data extraction tool engineered to harvest detailed Product information from Dubizzle's dominant marketplace.
- [**Dubizzle Product Details Scraper**](https://apify.com/ecomscrape/dubizzle-product-details-scraper): A specialized data extraction tool engineered to harvest detailed Product information from Dubizzle's dominant marketplace.

# Your feedback

We are always working to improve Actors' performance. So, if you have any technical feedback about Dubizzle Jobs Details Scraper or simply found a bug, please create an issue on the Actor's Issues tab in Apify Console.