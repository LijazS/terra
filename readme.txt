Step 1: make the directory

mkdir C:\terraform-providers\registry.terraform.io\hashicorp\azurerm\4.71.0\windows_amd64 -Force


Step 2: COpy the extracted files here : 

C:\terraform-providers\registry.terraform.io\hashicorp\azurerm\4.71.0\windows_amd64\terraform-provider-azurerm_4.71.0_windows_amd64.zip

Step 3: config terraform to not download:

notepad $env:APPDATA\terraform.rc

Step 4: paste and save:

provider_installation {
  filesystem_mirror {
    path    = "C:/terraform-providers"
    include = ["registry.terraform.io/hashicorp/azurerm"]
  }

  direct {
    exclude = ["registry.terraform.io/hashicorp/azurerm"]
  }
}

Step 5: clean the cache:

cd C:\Users\307481\Desktop\azure_vm

Remove-Item -Recurse -Force .terraform -ErrorAction SilentlyContinue
Remove-Item -Force .terraform.lock.hcl -ErrorAction SilentlyContinue

Step 6: RUnnn:

terraform init
terraform validate
terraform plan
