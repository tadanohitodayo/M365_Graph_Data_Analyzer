# M365_Graph_Data_Analyzer
Comprehensive Data Analytics Dashboard for Microsoft 365 Ecosystem.

## 📊 Project Overview
This tool integrates multiple Microsoft Graph API endpoints to analyze user activity and productivity patterns within the M365 environment.

## 🚀 Key Analytics Features
- **Email Volume Trends**: Visualizes daily/weekly email reception frequency using OData query filters.
- **Calendar Time Allocation**: Calculates total meeting hours and categorizes events to optimize schedules.
- **Data Mutation Analysis**: Tracks the ratio of Read/Unread status using PATCH operations.
- **Performance Insights**: Measures API response times across different endpoints (Mail, Calendar, OneDrive).

## 🛠️ Technical Stack
- **Framework**: .NET 10.0 (Windows Forms)
- **Authentication**: Azure.Identity (Interactive Browser Flow)
- **API**: Microsoft Graph SDK v5
- **Data Processing**: LINQ-based aggregation and sorting
