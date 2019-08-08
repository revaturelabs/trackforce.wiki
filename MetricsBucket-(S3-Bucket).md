# Installation and Setup


1. `npm install -y`

2. Set system variables with AMI credentials
        
         METRICSS3ACCKEY = [s3-access-key]
         METRICSS3SECKEY = [s3-secret-key]

3. Set environment.prod.ts and environment.ts variables
      * bucketName     (name of bucket)
      * [region](https://docs.aws.amazon.com/general/latest/gr/rande.html) (us-east-1, us-west-2, eu-west-1)
      * s3appfolder     (the s3 _folder_ you want to send the build application)

4. `ng build --baseHref="./"`

### Additional Steps for static webhosting on S3:

5. Install and configure the AWS CLI: [Follow Step 2](https://aws.amazon.com/getting-started/tutorials/backup-to-s3-cli/)

6. `aws s3 cp [path/to/angular/dist/appname] s3://[bucketName]/[s3appfolder] --recursive`