{
  entities: {
    users: {
       byId: {
            1: { 
               id: 1,
               user_tag: "denji#1234",
               email: "chainsaw@gmail.com",
               avatar: "csm.png",
               status: 'away'
            },
            2: { 
               id: 2,
               user_tag: "ichigo#1234",
               email: "zangetsu@gmail.com",
               avatar: "strawberry.png",
               status: 'online'
            },
           3: { 
               id: 3,
               user_tag: "yamamoto#1234",
               email: "fire@gmail.com",
               avatar: "Sword.png",
               status: 'online'
            },
       },
       allIds: [1,2,3]
    },

    servers: {
       byId: {
            1: { 
               id: 1,
               name: "Soul Society",
               owner_id: 2,
               is_public: true
            },
            2: { 
               id: 2,
               name: "13 Court Guards",
               owner_id: 3,
               is_public: false
            }
       },
       allIds: [1,2]
    },
    
    channels: {
       byId: {
            1: { 
               id: 1,
               name: "Swords",
               server_id: 1
            },
            2: { 
               id: 2,
               name: "Captains",
               server_id: 2,
            },
            3: { 
               id: 3,
               name: "Lieutenants",
               server_id: 2,
            }
       },
       allIds: [1,2,3]
    },

    conversations: {
       byId: {
            1: { 
               id: 1,
               title: "Ichigo, Denji",
               creator_id: 1
            },
            2: { 
               id: 2,
               title: "Sword Boys",
               creator_id: 2
            },
            3: { 
               id: 3,
               title: "Yamamoto, Denji, Ichigo",
               creator_id: 3
            },
  
       },
       allIds: [1,2,3]
    },

    messages: {
       byId: {
            1: { 
               id: 1,
               creator_id: 1,
               message_location_id: 1,
               replied_message_id: null,
               content: "The soul society is being invaded."
            },
            2: { 
               id: 2,
               creator_id: 2,
               message_location_id: 1,
               replied_message_id: 1,
               content: "I like swords."
            },
            3: { 
               id: 3,
               creator_id: 1,
               message_location_id: 1,
               replied_message_id: 2,
               content: "That is extremely mean"
            },
            4: { 
               id: 4,
               creator_id: 3,
               message_location_id: 2,
               replied_message_id: null,
               content: "Wow"
            },
            5: { 
               id: 5,
               creator_id: 2,
               message_location_id: 3,
               replied_message_id: null,
               content: "POWER"
            }     
       },
       allIds: [1,2,3,4,5]
    },


    // Join Tables
    server_memberships: { byId: {}, allIds: [] }, 
    conversation_participants: { byId: {}, allIds: [] },
    friendships : { byId: {}, allIds: [] },
  },

  session: {
    currentUserId: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}