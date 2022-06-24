    store = {
      session: {},
      spots: {
          spotId: {
              spotData {createdBy user, address, price, etc. },
              }
              },
              images: {normalizedImageData}
          },
          optionalOrderedList: []
      }
      bookings: {
          bookingId: {
              bookingData {startDate, endDate},
              user: {userData of user that booked},
              spot: {spotData for the booking}
          },
          optionalOrderedList: []
      }
      images: {
        imageId: {
            imageData {url},
            spot
          },
        }
      }