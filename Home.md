how to install docker into another disk on windows os
by PowerShell
Start-Process -FilePath "Docker Desktop Installer.exe" -ArgumentList "install -accept-license --installation-dir='G:\docker_data\Docker' --wsl-default-data-root='G:\docker_data\wsl' --windows-containers-default-data-root='G:\docker_data\Default'" -Wait
---------------------------



/: Root directory, the top level of the file system.
/home: User home directories.
/bin: Essential binary executables.
/sbin: System administration binaries.
/etc: Configuration files.
/var: Variable data (logs, spool files).
/usr: User programs and data.
/lib: Shared libraries.
/tmp: Temporary files.



Welcome to the azure_tutorials wiki!

zhas_ac [ ~ ]$ az vm create --resource-group learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7 --name my-vm --public-ip-sku Standard --image Ubuntu2204 -
-admin-username azureuser --generate-ssh-keys
SSH key files '/home/zhas_ac/.ssh/id_rsa' and '/home/zhas_ac/.ssh/id_rsa.pub' have been generated under ~/.ssh to allow SSH access to the VM. If using machines without permanent storage, back up your keys to a safe location.
{
  "fqdns": "",
  "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Compute/virtualMachines/my-vm",
  "location": "westus",
  "macAddress": "60-45-BD-06-EA-0F",
  "powerState": "VM running",
  "privateIpAddress": "10.0.0.4",
  "publicIpAddress": "13.83.86.54",
  "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7",
  "zones": ""
}


zhas_ac [ ~ ]$ az vm extension set --resource-group learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7  --vm-name my-vm --name customScript --publisher Mi
crosoft.Azure.Extensions --version 2.1 --settings '{"fileUris":["https://
raw.githubusercontent.com/MicrosoftDocs/mslearn-welcome-to-azure/master/c
onfigure-nginx.sh"]}' --protected-settings '{"commandToExecute": "./confi
gure-nginx.sh"}'
{
  "autoUpgradeMinorVersion": true,
  "enableAutomaticUpgrade": null,
  "forceUpdateTag": null,
  "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Compute/virtualMachines/my-vm/extensions/customScript",
  "instanceView": null,
  "location": "westus",
  "name": "customScript",
  "protectedSettings": null,
  "protectedSettingsFromKeyVault": null,
  "provisionAfterExtensions": null,
  "provisioningState": "Succeeded",
  "publisher": "Microsoft.Azure.Extensions",
  "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7",
  "settings": {
    "fileUris": [
      "https://raw.githubusercontent.com/MicrosoftDocs/mslearn-welcome-to-azure/master/configure-nginx.sh"
    ]
  },
  "suppressFailures": null,
  "tags": null,
  "type": "Microsoft.Compute/virtualMachines/extensions",
  "typeHandlerVersion": "2.1",
  "typePropertiesType": "customScript"
}


zhas_ac [ ~ ]$ az vm list
[Warning] This output may compromise security by showing the following secrets: linuxConfiguration, publicKeys, ssh, keyData, osProfile. Learn more at: https://go.microsoft.com/fwlink/?linkid=2258669
[
  {
    "additionalCapabilities": null,
    "applicationProfile": null,
    "availabilitySet": null,
    "billingProfile": null,
    "capacityReservation": null,
    "diagnosticsProfile": null,
    "etag": "\"1\"",
    "evictionPolicy": null,
    "extendedLocation": null,
    "extensionsTimeBudget": null,
    "hardwareProfile": {
      "vmSize": "Standard_DS1_v2",
      "vmSizeProperties": null
    },
    "host": null,
    "hostGroup": null,
    "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/LEARN-045B2E36-5E2D-47B0-B66F-1BB0B72086B7/providers/Microsoft.Compute/virtualMachines/my-vm",
    "identity": null,
    "instanceView": null,
    "licenseType": null,
    "location": "westus",
    "managedBy": null,
    "name": "my-vm",
    "networkProfile": {
      "networkApiVersion": null,
      "networkInterfaceConfigurations": null,
      "networkInterfaces": [
        {
          "deleteOption": null,
          "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Network/networkInterfaces/my-vmVMNic",
          "primary": null,
          "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7"
        }
      ]
    },
    "osProfile": {
      "adminPassword": null,
      "adminUsername": "azureuser",
      "allowExtensionOperations": true,
      "computerName": "my-vm",
      "customData": null,
      "linuxConfiguration": {
        "disablePasswordAuthentication": true,
        "enableVmAgentPlatformUpdates": null,
        "patchSettings": {
          "assessmentMode": "ImageDefault",
          "automaticByPlatformSettings": null,
          "patchMode": "ImageDefault"
        },
        "provisionVmAgent": true,
        "ssh": {
          "publicKeys": [
            {
              "keyData": "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDTV9sruwB8C2Y4YD3+Jo9ZNOIN3qxozjamUBiqrLjUtE9zxj2PWgWmadeNk5vcZAroOWgXhJipMbqs/07J8PAllNRypU1rJKI8iV5oltweJEWzz7tVXZ9ZJw/MBMazXuUJarpbKE/UmEtL3GEsh3dJV0OAHO399eGot6MhsJ4T3bIw/q77YXxxxrpc/Y1pjO417fM/562tU4A6WluigmOg/nOc3+HOPHFinmVLPt1l7EqHwtBAORy8bVtMp9i+L1Di+hnsudJwKLgWGxy248yNkv8SefuUo2OVzwySAcL4bPLv7nrKAlKEyeCPLAbtK651IrfigOBNzaUSrgNWicoL",
              "path": "/home/azureuser/.ssh/authorized_keys"
            }
          ]
        }
      },
      "requireGuestProvisionSignal": true,
      "secrets": [],
      "windowsConfiguration": null
    },
    "plan": null,
    "platformFaultDomain": null,
    "priority": null,
    "provisioningState": "Succeeded",
    "proximityPlacementGroup": null,
    "resourceGroup": "LEARN-045B2E36-5E2D-47B0-B66F-1BB0B72086B7",
    "resources": [
      {
        "autoUpgradeMinorVersion": null,
        "enableAutomaticUpgrade": null,
        "forceUpdateTag": null,
        "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/LEARN-045B2E36-5E2D-47B0-B66F-1BB0B72086B7/providers/Microsoft.Compute/virtualMachines/my-vm/extensions/customScript",
        "instanceView": null,
        "location": null,
        "name": null,
        "protectedSettings": null,
        "protectedSettingsFromKeyVault": null,
        "provisionAfterExtensions": null,
        "provisioningState": null,
        "publisher": null,
        "resourceGroup": "LEARN-045B2E36-5E2D-47B0-B66F-1BB0B72086B7",
        "settings": null,
        "suppressFailures": null,
        "tags": null,
        "type": null,
        "typeHandlerVersion": null,
        "typePropertiesType": null
      }
    ],
    "scheduledEventsPolicy": null,
    "scheduledEventsProfile": null,
    "securityProfile": {
      "encryptionAtHost": null,
      "encryptionIdentity": null,
      "proxyAgentSettings": null,
      "securityType": "TrustedLaunch",
      "uefiSettings": {
        "secureBootEnabled": true,
        "vTpmEnabled": true
      }
    },
    "storageProfile": {
      "dataDisks": [],
      "diskControllerType": "SCSI",
      "imageReference": {
        "communityGalleryImageId": null,
        "exactVersion": "22.04.202408010",
        "id": null,
        "offer": "0001-com-ubuntu-server-jammy",
        "publisher": "Canonical",
        "sharedGalleryImageId": null,
        "sku": "22_04-lts-gen2",
        "version": "latest"
      },
      "osDisk": {
        "caching": "ReadWrite",
        "createOption": "FromImage",
        "deleteOption": "Detach",
        "diffDiskSettings": null,
        "diskSizeGb": 30,
        "encryptionSettings": null,
        "image": null,
        "managedDisk": {
          "diskEncryptionSet": null,
          "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Compute/disks/my-vm_disk1_393d24e4606c4074b796a9379580c22d",
          "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7",
          "securityProfile": null,
          "storageAccountType": "Premium_LRS"
        },
        "name": "my-vm_disk1_393d24e4606c4074b796a9379580c22d",
        "osType": "Linux",
        "vhd": null,
        "writeAcceleratorEnabled": null
      }
    },
    "tags": {},
    "timeCreated": "2024-08-16T12:13:05.474205+00:00",
    "type": "Microsoft.Compute/virtualMachines",
    "userData": null,
    "virtualMachineScaleSet": null,
    "vmId": "754ad057-9c75-4836-85a5-40368601e2b8",
    "zones": null
  }
]


zhas_ac [ ~ ]$ IPADDRESS="$(az vm list-ip-addresses --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --name my-vm --query "[].virtualMachine.network.publicIpAddresses[*].ipAddress" --output tsv)"
zhas_ac [ ~ ]$ curl --connect-timeout 5 http://$IPADDRESS
curl: (28) Failed to connect to 13.83.86.54 port 80 after 5003 ms: Timeout was reached
zhas_ac [ ~ ]$ echo $IPADDRESS
13.83.86.54
zhas_ac [ ~ ]$ az network nsg list --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --query '[].name' --output tsv
my-vmNSG
zhas_ac [ ~ ]$ my-vmNSG
bash: my-vmNSG: command not found
zhas_ac [ ~ ]$ az network nsg rule list --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --nsg-name my-vmNSG
[
  {
    "access": "Allow",
    "destinationAddressPrefix": "*",
    "destinationAddressPrefixes": [],
    "destinationPortRange": "22",
    "destinationPortRanges": [],
    "direction": "Inbound",
    "etag": "W/\"62506d9a-8fff-4bea-b654-5b3b16ac74ce\"",
    "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Network/networkSecurityGroups/my-vmNSG/securityRules/default-allow-ssh",
    "name": "default-allow-ssh",
    "priority": 1000,
    "protocol": "Tcp",
    "provisioningState": "Succeeded",
    "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7",
    "sourceAddressPrefix": "*",
    "sourceAddressPrefixes": [],
    "sourcePortRange": "*",
    "sourcePortRanges": [],
    "type": "Microsoft.Network/networkSecurityGroups/securityRules"
  }
]


zhas_ac [ ~ ]$ az network nsg rule list --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --nsg-name my-vmNSG --query '[].{Name:name, Priority:priority, Port:destinationPortRange, Access:access}' --output table
Name               Priority    Port    Access
-----------------  ----------  ------  --------
default-allow-ssh  1000        22      Allow
zhas_ac [ ~ ]$ az network nsg rule create --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --nsg-name my-vmNSG --name allow-http --protocol tcp --priority 100 --destination-port-range 80 --access Allow
{
  "access": "Allow",
  "destinationAddressPrefix": "*",
  "destinationAddressPrefixes": [],
  "destinationPortRange": "80",
  "destinationPortRanges": [],
  "direction": "Inbound",
  "etag": "W/\"3d4cc658-e34d-4a9e-9b56-1db8a4c15ed2\"",
  "id": "/subscriptions/2e1983f3-941c-4481-8078-59770cd89928/resourceGroups/learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7/providers/Microsoft.Network/networkSecurityGroups/my-vmNSG/securityRules/allow-http",
  "name": "allow-http",
  "priority": 100,
  "protocol": "Tcp",
  "provisioningState": "Succeeded",
  "resourceGroup": "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7",
  "sourceAddressPrefix": "*",
  "sourceAddressPrefixes": [],
  "sourcePortRange": "*",
  "sourcePortRanges": [],
  "type": "Microsoft.Network/networkSecurityGroups/securityRules"
}


zhas_ac [ ~ ]$ az network nsg rule list --resource-group "learn-045b2e36-5e2d-47b0-b66f-1bb0b72086b7" --nsg-name my-vmNSG --query '[].{Name:name, Priority:priority, Port:destinationPortRange, Access:access}' --output table
Name               Priority    Port    Access
-----------------  ----------  ------  --------
default-allow-ssh  1000        22      Allow
allow-http         100         80      Allow
zhas_ac [ ~ ]$ curl --connect-timeout 5 http://$IPADDRESS
curl: (28) Failed to connect to 13.83.86.54 port 80 after 5002 ms: Timeout was reached
zhas_ac [ ~ ]$ curl 13.83.86.54
<html><body><h2>Welcome to Azure! My name is my-vm.</h2></body></html>
zhas_ac [ ~ ]$ curl --connect-timeout 5 http://$IPADDRESS
<html><body><h2>Welcome to Azure! My name is my-vm.</h2></body></html>
zhas_ac [ ~ ]$ 