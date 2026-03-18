provider "aws" {
  region = "us-east-1" # Change to your preferred region
}

# 1. Create the S3 Bucket
resource "aws_s3_bucket" "website_bucket" {
  bucket = "charen-website-bucket"
}

# 2. Configure Website Hosting
resource "aws_s3_bucket_website_configuration" "hosting" {
  bucket = aws_s3_bucket.website_bucket.id

  index_document {
    suffix = "index.html"
  }
}

# 3. Disable "Block Public Access" (Required for public policies)
resource "aws_s3_bucket_public_access_block" "public_access" {
  bucket = aws_s3_bucket.website_bucket.id

  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}

# 4. Attach the Public Read Policy
resource "aws_s3_bucket_policy" "allow_public_access" {
  bucket = aws_s3_bucket.website_bucket.id
  policy = file("policy.json")

  # Ensure public access is unblocked before applying the policy
  depends_on = [aws_s3_bucket_public_access_block.public_access]
}