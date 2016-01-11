**1. 避免 iCloud 自動同步，Documents 下的資料會自動備份到iCloud，對於過大的檔案，必須要避免同步。**
```Objective-C
- (BOOL)addSkipBackupAttributeToItemAtURL:(NSURL *)URL{
    NSError *error = nil;
    BOOL success = [URL setResourceValue: [NSNumber numberWithBool: YES]
                                  forKey: NSURLIsExcludedFromBackupKey error: &error];
    if(!success){
        NSLog(@"Error excluding %@ from backup %@", [URL lastPathComponent], error);
    }
    return success;
}


```