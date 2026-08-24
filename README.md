# README

User
 ├─ has_many :posts
 ├─ has_many :likes
 ├─ has_many :matches_as_user1, class_name: "Match", foreign_key: :user1_id
 ├─ has_many :matches_as_user2, class_name: "Match", foreign_key: :user2_id
 ├─ has_many :notifications
 └─ has_many :chats, foreign_key: :sender_id

Post
 ├─ belongs_to :user
 ├─ has_many :likes
 ├─ has_one_attached :video
 └─ (optional) belongs_to :store

Like
 ├─ belongs_to :user
 └─ belongs_to :post

Match
 ├─ belongs_to :user1, class_name: "User"
 └─ belongs_to :user2, class_name: "User"
    └─ has_many :chats

Notification
 └─ belongs_to :user

Chat
 ├─ belongs_to :match
 └─ belongs_to :sender, class_name: "User"

Store (optional)
 └─ has_many :posts

Group (optional)
 ├─ has_many :users
 └─ has_many :posts

Report (optional)
 ├─ belongs_to :user
 └─ belongs_to :post
