package com.sreekanth.restassured;

import io.restassured.RestAssured;
import static io.restassured.RestAssured.given;

public class RestAssuredBasics {

    public static void main(String[] args) {
        //Given - Enter all the input details
        //When - Submit the request -- resource and http will go here
        //Then - Validate the response

        //First set base URI of the endpoint
        RestAssured.baseURI = "????";

        //Start giving inputs and validate oupit in given().when().then();
        given().log().all().queryParam("Key", "qaclick123").header("Content-Type", "application/json")
                .body("{\n" +
                        "    \"location\": {\n" +
                        "        \"lat\": -38.383494,\n" +
                        "        \"lng\": 33.427362\n" +
                        "    },\n" +
                        "    \"accuracy\": 50,\n" +
                        "    \"name\": \"James Miller\",\n" +
                        "    \"phone_number\": \"(+91) 999 888 39   a37\",\n" +
                        "    \"address\": \"29, side layout, cohen 09\",\n" +
                        "    \"types\": [\n" +
                        "        \"park\",\n" +
                        "        \"shop\"\n" +
                        "    ],\n" +
                        "    \"website\": \"http://google.com\",\n" +
                        "    \"language\": \"English-IN\"\n" +
                        "}").when().post("maps/api/place/add/json")
                .then().log().all().assertThat().statusCode(200);


    }
}
