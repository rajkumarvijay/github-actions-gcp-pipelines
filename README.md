# github-actions-gcp-pipelines

gcloud iam service-accounts add-iam-policy-binding \
  github-actions@YOUR_PROJECT_ID.iam.gserviceaccount.com \
  --project=YOUR_PROJECT_ID \
  --role=roles/iam.workloadIdentityUser \
  --member="principalSet://iam.googleapis.com/projects/325365884884/locations/global/workloadIdentityPools/access/attribute.repository/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY"

  Step 1: Create workload identity federation in gcloud.
  Step 2: Create a service account with the necessary permissions and bind the policy to the service account.
  Step 3: Using the above command, bind the policy.
