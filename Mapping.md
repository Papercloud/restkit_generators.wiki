The mapping generator generates a category on `ModelName`, returning an appropriate `RKManagedObjectMapping` instance.

```
rails g rest_kit:mapping ModelName --ios-path=../path/to/ios/project/dir
```

The generated category generates the mapping of plain attributes on the model, as well as connections for relationships on that model. i.e. For a `Post` model like the below:

```
# == Schema Information
#
# Table name: jobs
#
#  id             :integer             not null, primary key
#  name_id        :string
#  views          :integer
#  user_id        :integer
#  created_at     :datetime         not null
#  updated_at     :datetime         not null
#

class Post < ActiveRecord::Base
  has_many :comments, as: :commentable
  belongs_to :user
  has_and_belongs_to_many :tags

  validates :name, presence: true
end
```

The mapping generator will generate the following category:
```
#import "MappingProtocol.h"

#import "_Post+Mapping.h"
#import "_Comment+Mapping.h"
#import "_User+Mapping.h"
#import "_Tag+Mapping.h"

@implementation _Post (Mapping)

+ (RKObjectMapping *)mapping
{
    RKManagedObjectStore *managedObjectStore = [RKManagedObjectStore defaultStore];
    RKEntityMapping *mapping = [RKEntityMapping mappingForEntityForName:@"Post"
                                                   inManagedObjectStore:managedObjectStore];
    mapping.identificationAttributes = @[@"primaryKey"];

    // Plain attributes
    [mapping addAttributeMappingsFromDictionary:
    @{
       @"id" : @"primaryKey",
       @"name" : @"name",
       @"date" : @"date",
       @"views" : @"views",
       @"user_id" : @"userId",
       @"comment_ids" : @"commentIds",
       @"tag_ids" : @"tagIds"
    }];

    [mapping addConnectionForRelationship:@"comments" connectedBy:@{ @"commentIds" : @"primaryKey"}];
    [mapping addConnectionForRelationship:@"tags" connectedBy:@{ @"tagIds" : @"primaryKey"}];

    [mapping addConnectionForRelationship:@"user" connectedBy:@{ @"userId" : @"primaryKey"}];

    if([Post respondsToSelector:@selector(customizeMapping:)]) {
      [[Post class] performSelector:@selector(customizeMapping:) withObject:mapping];
    }

    return mapping;
}

@end
```

## Customisation
Running the mapping generators for the first time will also generate a `MappingProtocol` header file, which declares a sole, optional method, `-(void)customizeMapping:(RKObjectMapping *)mapping`.

If you need to customise the mapping at all (i.e. value transformers on a field, extra mappings), just implement that method on your model and the mapping category will automatically perform that method on the mapping, returning the modified version.

**Post.h**
```
#import <Generated/MappingProtocol.h>
#import "_Post.h"

@interface Post : _Post <MappingProtocol>
@end
```

**Post.m**
```
#import "Post.h"

@implementation Post

- (void)customizeMapping:(RKObjectMapping *)mapping
{
    RKAttributeMapping *someOtherMapping = [RKAttributeMapping attributeMappingFromKeyPath:@"aPath" toKeyPath:@"anotherPath"];
    [mapping addPropertyMapping:someOtherMapping];
}

@end
```