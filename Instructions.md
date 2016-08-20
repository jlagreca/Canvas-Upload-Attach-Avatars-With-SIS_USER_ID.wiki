This script has been modified to use SIS_USER_IDs as apposed to Canvas_IDs to upload and attach avatars. The script works by creating a folder for each user in their files, uploading the file and linking to their Avatar

You first need to update these variables:

working_path = './'         # Base working path of this script, where everything will be housed

csv_filename = 'images.csv' # MUST be full path relative to working_path above.  

                            #   This file contains the three columns 
                            #   - SIS_user_id  - THE USER's SIS_ID
                            #   - image_filename - The file name for THIS User including .jpg etc
                            #   - image_filetype the filetype of the image.  This will be something like
                            #     jpeg, png, gif. 

                      
images_path = 'avatars/'  # This is the name of the folder than houses the images.  It
                          # MUST be relative to the working_path
log_filename = 'log.txt'    # This is the name of the file that will receive all of the
                            # script output 
                            # Example: '/Users/Documents/Schools/log.txt',
                            # AGAIN relative to working_path

domain = 'SOMETHING.instructure.com'
access_token = "YOURCANVASADMINTOKENGOESHERE"
