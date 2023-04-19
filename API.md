## Bulk operations

| HTTP-Verb | Route                | Method                                | Description  |
|-----------|----------------------|---------------------------------------|--------------|
| POST      | api/v1/resource/bulk | api\v1\ResourceController@bulkStore   | Bulk import  |
| PUT       | api/v1/resource/bulk | api\v1\ResourceController@bulkUpdate  | Bulk update  |
| DELETE    | api/v1/resource/bulk | api\v1\ResourceController@bulkDestroy | Bulk delete  |


### Example for room membership

| HTTP-Verb | Route                           | Method                                  | Description                  |
|-----------|---------------------------------|-----------------------------------------|------------------------------|
| POST      | api/v1/rooms/{room}/member/bulk | api\v1\RoomMemberController@bulkStore   | Bulk import of room members  |
| PUT       | api/v1/rooms/{room}/member/bulk | api\v1\RoomMemberController@bulkUpdate  | Bulk update of room members  |
| DELETE    | api/v1/rooms/{room}/member/bulk | api\v1\RoomMemberController@bulkDestroy | Bulk delete of room members  |